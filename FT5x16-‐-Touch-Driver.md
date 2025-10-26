# 1. Introdução

Este módulo implementa o driver para telas de toque capacitivas FT5x16/FT5316, oferecendo suporte a:

- Multitouch configurável
- Callback de eventos
- Polling de eventos no loop principal
- Transformação de coordenadas (espelhamento, escala)
- Debounce temporal e espacial

O driver separa <b>eventos crus do hardware</b> (`touchPoints`) dos <b>eventos lógicos de tela</b> (`_eventBuffer`), garantindo precisão na detecção de <b>DOWN</b>, <b>MOVE</b> e <B>UP</b>.

# 2. Arquitetura Geral

## ⚙️ Estruturas de Dados e Enums

```cpp
struct TouchPoint {
    uint16_t x, y;
    uint8_t id;
    uint8_t weight;
    TouchEvent event;
    void reset() { x=0; y=0; id=0; weight=0; event=TouchEvent::Unknown; }
};
```

```cpp
struct TouchHistory {
    bool active;
    uint32_t lastSeen;
    TouchPoint prev;
    void reset() { active=false; lastSeen=0; prev.reset(); }
};
```

```cpp
struct TouchEventBuffer {
    struct Event { uint8_t id; uint16_t x,y; TouchEvent event; TouchTransition transition; } events[FT5316_MAX_TOUCHES];
    uint8_t count;
    void reset() { count=0; for(uint8_t i=0;i<FT5316_MAX_TOUCHES;i++) events[i]={0,0,0,TouchEvent::Unknown,TouchTransition::TOUCH_NONE}; }
};
```

```cpp
enum class TouchEvent { Unknown, Press, Release, Change };
```

```cpp
enum class TouchTransition { TOUCH_NONE, TOUCH_DOWN, TOUCH_MOVE, TOUCH_UP };
```


## ⚙️ Fluxo do Sistema (Arquitetura da Leitura de Toque)

```text
          ┌─────────────────┐
          |   Hardware      |
          |   FT5x16 Touch  |
          └─────────────────┘
                  | ← Lê dados crus do hardware via I2C 0x03..0x08 (Touch1..Touch5)
                  ▼
┌───────────────────────────────────────────┐
|  getTouches()                             |
|───────────────────────────────────────────|
| - Lê FT_TD_STATUS (n toques)              |─────────────────────────┐
| - Limita por _numtouchesallow/_allowMulti |                         |
| - Lê dados brutos de cada toque           |                         |
|   (X, Y, ID, weight, evento)              |                         | 
| - - Atualiza touchPoints[]                |                         |
└───────────────────────────────────────────┘                         |
                  |                                                   |
                  ▼                                                   | 
         ┌─────────────────┐                                          |
         |  _touchPoints[] | ← Dados crus do controlador              |
         └─────────────────┘                                          |
                  |                                                   |
                  ▼                                                   |
┌─────────────────────────────────────────────────┐                   |
| ProcessTouchEvents()                            | <─────────────────┘
|─────────────────────────────────────────────────|
| - Analisa eventos                               |
| - Debounce temporal                             |
| - Debounce espacial                             |
| - Atualiza histórico                            |
|─────────────────────────────────────────────────|
| Para cada _touchPoints[i]:                      |
| - Compara com _history[i]                       |
| - Detecta transição:                            |
|   TOUCH_DOWN / TOUCH_MOVE / TOUCH_UP            |            ┌──────────────────┐
| - Atualiza _history[i] (active, lastSeen, prev) | ──────────>|   _history[]     | ← Armazena memória de estado de cada toque
| - Aplica ApplyTransform(x,y → evt.x, evt.y)     |            └──────────────────┘
| - Salva evento em _eventBuffer[]                |
| - Atualiza _touchcount e _newtouch              |
└─────────────────────────────────────────────────┘
                  |
                  ▼
        ┌──────────────────┐
        |  _eventBuffer[]  | ← Armazena eventos lógicos: DOWN, MOVE, UP
        └──────────────────┘
                  |
                  ▼
┌─────────────────────────────────────────────────┐
|                  Poll()                         | ← Atualiza buffer e dispara callback
|─────────────────────────────────────────────────|
| 1. _eventBuffer.reset()                         |
| 2. getTouches()                                 |
| 3. ProcessTouchEvents()                         |
| 4. Dispara callbacks:                           |
|    for i in _eventBuffer.count:                 |
|      if (_UserCallback && _callbackenable)      |
|         _UserCallback(_eventBuffer[i])          |
| 5. Atualiza _newtouch = (_touchcount > 0)       | 
└─────────────────────────────────────────────────┘
                |
                ▼
     ┌─────────────────────────────────────┐
     |        Usuário / Aplicação          | ← Recebe eventos já processados
     |─────────────────────────────────────|
     | - Define Callback de usuário        |
     | - Pode chamar SampleTouch(i, &x,&y) |
     |   - Consome eventos (TOUCH_UP)      |
     |   - Aplica ApplyTransform()         |
     | - Recebe Callback para cada evento  |
     └─────────────────────────────────────┘
```

💬 <b>Explicação resumida<b/>

|Etapa                      | Função / Módulo       | Descrição detalhada                            |
|:--------------------------|:----------------------|:-----------------------------------------------|
|1️⃣ Hardware                | FT5x16 | Controlador de toque capacitivo que comunica via barramento I2C, fornecendo posições brutas (x, y) e o número de toques detectados. |
|2️⃣ getTouches()            | Driver de leitura     | Lê os registros do FT5x16 e preenche o vetor interno touchPoints[] com dados crus, sem interpretação lógica. |
|3️⃣ ProcessTouchEvents()    | Núcleo lógico         | Converte dados crus em eventos lógicos (TOUCH_DOWN, TOUCH_MOVE, TOUCH_UP). Aplica filtros de debounce temporal e espacial, atualiza o _history[], e grava os resultados no _eventBuffer. |
|4️⃣ _eventBuffer[]          | Buffer de eventos     | Estrutura intermediária que armazena apenas os eventos válidos e já transformados. É lido pelo sistema principal ou pelo Poll(). |
|5️⃣ _touchPoints[]          |  Eventos de hardware  | <ul><li>Array de pontos crus do hardware (x, y, id, weight, event)</li><li>Sempre atualizado por getTouches()</li></ul> |
|6️⃣ Poll()                  | Camada de aplicação   | Coordena a leitura completa do ciclo: limpa o buffer anterior, chama getTouches(), processa eventos e, se houver callback habilitado, dispara um evento por toque detectado. |
|7️⃣ SampleTouch()           | Aplicação do usuário  | <ul><li>Permite ao usuário pegar e consumir um toque específico</li><li>Marca _eventBuffer[i].transition = TOUCH_UP após leitura</li></ul> |
|8️⃣ User Callback           | Aplicação do usuário  | Função definida externamente que recebe cada evento processado (ex: para atualizar uma interface gráfica, acionar botões, etc). |
|9️⃣                         |                       |                                                                                                  |

🧠 <b>Resumo conceitual</b>

- hardware (FT5x16) fornece apenas dados crus, sem contexto lógico.
- driver (`getTouches` + `ProcessTouchEvents`) transforma esses dados em eventos de alto nível.
- `_eventBuffer` atua como ponte entre o núcleo lógico e o aplicativo.
- `Poll()` é o elo principal: faz a varredura completa e garante que os eventos cheguem sincronizados ao callback do usuário.

## ⚙️ Fluxo interno da função `ProcessTouchEvents()`

```text
  ┌──────────────────────────────────────────────────────┐
  │                 FT::ProcessTouchEvents()             │
  └──────────────────────────────────────────────────────┘
                         │                      |
                         ▼                      ▼
            ┌────────────────────────┐   ┌────────────────┐ 
            │ Marca o tempo atual    │   │ scaleX/scaleY  │  ← scala de ajuste/inversão da tela
            │ now = millis()         │   └────────────────┘
            └────────────────────────┘
                         │
                         ▼
      ┌────────────────────────────────────────┐
      │ Para cada ponto de toque (0.._max)     │
      └────────────────────────────────────────┘
                         │
                         ▼
          ┌────────────────────────────┐
          │ curr = touchPoints[i]      │  ← Ponto atual
          │ hist = _history[i]         │  ← Histórico anterior
          └────────────────────────────┘
                         │
                         ▼
     ┌────────────────────────────────────────────┐
     │ Verifica se o toque atual está ativo:      │
     │ Press ou Change                            │
     └────────────────────────────────────────────┘
             │                       │
        (Sim)▼                  (Não)▼
    ┌─────────────────┐   ┌─────────────────────────┐
    │   Novo toque?   │   │ curr.event == Release?  │
    └─────────────────┘   └─────────────────────────┘
              │                      │
         (Sim)▼                 (Sim)▼
      ┌──────────────┐      ┌──────────────────────┐
      │ TOUCH_DOWN   │      │ TOUCH_UP             │
      │ Ativa hist   │      │ Desativa hist        │
      │ ++_touchcount│      │ --_touchcount        │
      └──────────────┘      └──────────────────────┘
              │                     │
              └──────────┬──────────┘
                         ▼
               ┌──────────────────────┐
               │ Movimento detectado? │
               └──────────────────────┘
                         │
                 (Sim)───┴───(Não)
                         │
                         ▼
                ┌────────────────────┐
                │ TOUCH_MOVE         │
                │ Atualiza prev/tempo│
                └────────────────────┘
                         │
                         ▼
          ┌──────────────────────────────────┐
          │ Se (transição != TOUCH_NONE):    │
          │  → Salva em _eventBuffer.events  │
          │  → Aplica ApplyTransform()       │
          │  →  _eventBuffer.count++         │
          └──────────────────────────────────┘
                         │
                         ▼
               ┌────────────────────┐
               │ Fim do loop i++    │
               └────────────────────┘
                         │
                         ▼
         ┌────────────────────────────────┐
         │ Retorna _eventBuffer.count     │
         │ → número total de eventos      │
         └────────────────────────────────┘
```

💬 <b>Explicação resumida<b/>

- touchPoints[i] → Armazena as leitura mais recente do hardware cruas (valores crus vindos do controlador FT5x16).
  - Array de pontos crus do hardware (x, y, id, weight, event).
  - Sempre atualizado por `getTouches()`. 
- _history[i] → Armazena o último estado conhecido de cada ponto/toque (ativo, posição, tempo).
  - Armazena:
    - active → se o toque está sendo considerado.
    - prev → último ponto (X,Y,event).
    - lastSeen → tempo do último evento.
  - Serve para detectar TOUCH_DOWN, TOUCH_MOVE e TOUCH_UP.
  - Toques extras permanecem em _history[] para futuras leituras.
- Debounce temporal (_transition_time_ms) → Evita que pequenas vibrações sejam interpretadas como movimento.
- Debounce espacial (FT_TOUCH_DEBOUNCE_PX) → Ignora microdeslocamentos de poucos pixels.
- _eventBuffer → Armazena os eventos lógicos já processados (TOUCH_DOWN, MOVE, UP...) que serão consumidos.
  - Buffer de eventos processados.
  - Cada entrada contém: id, x, y, event, transition.
  - Limpo no início de `Poll()` e preenchido em `ProcessTouchEvents()`.
  - Serve para callbacks e SampleTouch().
- Retorno final → O total de eventos gerados nesse ciclo (utilizado por Poll() para disparar callbacks).
- _touchcount → Contador de toques ativos
- _newtouch  → Flag global que indica novo toque ou movimento
- _numtouchesallow → quantos toques processar do hardware.
- _allowmultitouch → habilita múltiplos toques.
- scaleX/scaleY → Fatores de transformação de coordenadas

## ⚙️ Descrição de Blocos

| Bloco                | Função              | Detalhes                                          |
|:---------------------|:--------------------|:--------------------------------------------------|
| Hardware             | Sensor FT5x16       | Detecta toques e envia coordenadas cru            |
| getTouches()         | Leitura I2C         | Lê registros de toque, limita multitouch          |
| ProcessTouchEvents() | Núcleo do driver    | Transforma coordenadas, aplica debounce, atualiza histórico, gera eventos lógicos|
| _eventBuffer         | Buffer de eventos   | Guarda eventos válidos do ciclo, usado por Poll() |
| Poll()               | Loop principal      | Atualiza buffer e dispara callback se habilitado  |
| User Callback        | Aplicação           | Recebe eventos transformados e processados        |

## ⚙️ Funções Principais

| Função                 | Parâmetro                      | Retorno | Descrição
|:-----------------------|:-------------------------------|:--------|:------------------------------------------------------------------------|
| Begin()                | uint8_t addr                   | bool    | Inicializa hardware, configura I2C, reset e registradores FT5x16        |
| Reset()                |                                | void    | Limpa _touchPoints[], _history[] e _eventBuffer[]                       |
| getTouches()           |                                | uint8_t | Lê toques de hardware, atualiza `_touchPoints[]`, limite de multitouch  |
| PrrocessToucheEvents() |                                | uint8_t | Converte toques crus em eventos lógicos, atualiza _history[] e _eventBuffer[], aplica debounce e histórico |
| Poll()                 |                                | void    | Atualiza buffer, dispara callback se habilitado                         |
| SampleTouch()          | uint8_t index, uint16_t* x, *y | bool    | Consome eventos lógicos de buffer, transformadas de coordenadas e consome o evento|
| EnableInterrupt()      | bool enable                    | bool    | Ativa/desativa interrupção de hardware e limpa flags                    |
| Enable()               |                                | void    | Ativa interrupção de hardware e limpa flags                             |
| Disable()              |                                | void    | Desativa interrupção de hardware e limpa flags                          |
| AllowMultitouch()      | bool enable                    | void    | Habilita ou desabilita múltiplos toques                                 |
| setNumTouches()        | uint8_t num                    | void    | Limita número de toques processados                                     |
| setDisplayArea()       | uint16_t w, h                  | void    | Configura área lógica da tela                                           |
| setTouchArea()         | uint16_t w, h, bool inverted   | void    | Configura área sensível e montagem invertida                            |
| ApplyTransform()       | uint16_t x_in, y_in, &x_out, &y_out | void    | Aplica escala e inversão de coordenadas scaleX/scaleY              |                            

## ⚙️ Ciclo de Vida das Variáveis

| Variável/Struct        | Inicialização               | Atualização                                   | Uso principal                                  |
|:-----------------------|:----------------------------|:----------------------------------------------|:-----------------------------------------------|
| _touchPoints[i]        | Leitura I2C                 | getTouches()                                  | Coordenadas crus do hardware                   |
| _history[i]            | reset()                     | ProcessTouchEvents()                          | Debounce, timeout, MOVE/UP/DOWN                |
| _eventBuffer.events[i] | reset()                     | ProcessTouchEvents()                          | Evento lógico entregue ao usuário              |
| _touchcount            | 0                           | incrementa/decrementa em ProcessTouchEvents() | Contagem de toques ativos                      |
| _newtouch              | false                       | Setado por ISR ou ProcessTouchEvents()        | Indica toque novo                              |
| scaleX/scaleY          | calculado via ScaleFactor() | recalculado em setTouchArea()/setDisplayArea()| Transformação de coordenadas                   |

## ⚙️ Buffers e History

<b>_eventBuffer</b>

```cpp
struct TouchEventBuffer {
  TouchEventInfo events[FT5316_MAX_TOUCHES];
  uint8_t count;                            
  
  void reset() {
    count = 0;
    for (uint8_t i = 0; i < FT5316_MAX_TOUCHES; i++) {
      events[i].reset();
    }
  }
};
```

- Estrutura que armazena eventos processados: DOWN, MOVE, UP.
- count → número de eventos válidos no ciclo.
- Resetado no início de Poll().

<b>_history</b>

```cpp
struct TouchHistory {
    bool active = false;
    uint32_t lastSeen = 0;
    TouchPoint prev{};

    void reset() {
      active = false;
      lastSeen = 0;
      prev = {0, 0, 0, 0, TouchEvent::Unknown};
    }
};
```

- Mantém estado anterior de cada ponto de toque:
  - `active` → se o toque está ativo
  - `lastSeen` → timestamp da última mudança
  - `prev` → última posição e evento

- Usado para:
  - Evitar múltiplos eventos por flicks rápidos
  - Aplicar debounce temporal e espacial
  - Determinar transições TOUCH_DOWN, TOUCH_MOVE, TOUCH_UP

## ⚙️ Regras de Execução de ProcessTouchEvents()

  1. Execução para cada ponto `_maxmultitouch`

  2. Itera sobre _touchPoints[]:
     - Identifica cada ponto ativo (Press ou Change)
     - Compara com _history[i] para detectar DOWN, MOVE ou UP

  3. Debounce espacial:
     - Calcula deslocamento (dx, dy) entre posição atual e anterior
     - Só considera MOVE se ultrapassar FT_TOUCH_DEBOUNCE_PX
  
  4. Debounce temporal:
     - Considera delta = now - hist.lastSeen
     - MOVE só é registrado se delta > _transition_time_ms ou debounce desabilitado

  5. Liberação (UP):
     - Se evento Release ou timeout > FT_TOUCH_TIMEOUT_MS
     - _history[i].active é marcado como false
     - _touchcount--

  6. Atualiza _eventBuffer[]:
     - Armazena id, evento, transição e coordenadas transformadas
     - _eventBuffer.count++

  7. Flag _newtouch:
     - True se algum toque ainda está ativo
     - False quando todos os toques foram consumidos

<b>Exemplo de fluxo de toque:</b>
- Toque DOWN: _history.active=false → DOWN, _touchcount++, _newtouch=true
- Movimento MOVE: _history.active=true + deslocamento + debounce ok → MOVE, _history.prev atualizado
- Liberação UP: _history.active=true + evento Release ou timeout → UP, _touchcount--, _newtouch atualizado

## ⚙️ Fluxo de Execução de ProcessTouchEvents()

1. Para cada ponto (`_maxmultitouch`):

- Se `TouchEvent::Press` ou `TouchEvent::Change`:
  - Se `!hist.active` → TOUCH_DOWN
  - Se `hist.active` → calcula deslocamento (dx, dy)
    - Se deslocamento > limite e tempo > _transition_time_ms → TOUCH_MOVE

- Se `TouchEvent::Release`:
  - Se `hist.active` → TOUCH_UP

2. Timeout: se ativo e tempo desde `lastSeen` > FT_TOUCH_TIMEOUT_MS → TOUCH_UP

3. Eventos válidos são gravados em `_eventBuffer` com coordenadas transformadas

- `_touchcount` e `_newtouch` atualizados

## ⚙️ Callback e Polling

- <b>Poll()</b>
  - Limpa _eventBuffer
  - Chama getTouches() → atualiza touchPoints crus
  - Chama ProcessTouchEvents() → preenche buffer com eventos lógicos
  - Dispara callback para cada evento processado

- <b>User Callback</b>

```cpp
void myTouchCallback(const TouchEvent_t& evt, uint8_t index, uint8_t total)
{
    Serial.printf("Evento %u/%u: id=%u x=%u y=%u type=%u\n",
                  index+1, total, evt.id, evt.x, evt.y, (uint8_t)evt.transition);
}
```

- `_newtouch` → true se há pelo menos um toque ativo
- `_touchcount` → número de toques ativos

## ⚙️ Configurações e Parâmetros

| Parâmetro/Flag        | Função / Efeito                               |
|:----------------------|:----------------------------------------------|
|_allowmultitouch       | Habilita múltiplos toques simultâneos         |
|_numtouchesallow       | Quantidade máxima de toques processados       |
|_debouncetouch         | Ativa/desativa debounce temporal              |
|_transition_time_ms    | Tempo mínimo entre transições DOWN → MOVE     |
|_inverted_mount        | Espelha coordenadas se tela montada invertida |
|_width/_height         | Área de touch definida (coordenadas cruas)    |
|_dispwidth/_dispheight | Área de display para escala                   |

## Exemplos de Uso de funções

```cpp
FT touch(21, 22, 18, 19);   // SDA, SCL, INT, RST

void setup() {
    Serial.begin(115200);
    touch.Begin(0x38);       // Endereço I2C
    touch.setDisplayArea(800, 480);
    touch.AllowMultitouch(true);
}

void loop() {
    touch.Poll();            // Atualiza toques e dispara callbacks
    uint16_t x, y;
    if (touch.SampleTouch(1, &x, &y)) {
        Serial.printf("Toque 1: x=%u, y=%u\n", x, y);
    }
}
```

## ⚙️ Casos Especiais

- Polling vs ISR: _useinterrupt determina se o driver reage via ISR ou polling
- Debounce: controle tanto espacial (px) quanto temporal (ms)
- Timeout: toques não liberados são considerados UP após FT_TOUCH_TIMEOUT_MS
- Montagem invertida: _inverted_mount espelha e aplica escala correta

## ⚙️ Apêndice A – Fluxo de eventos de toque

### 1️⃣ Estruturas principais

|Estrutura      | Função                                                                  | Observações |
|:--------------|:------------------------------------------------------------------------|:------------|
|touchPoints[]  | Armazena toques crus lidos do hardware (coordenadas, ID, peso, evento). | Atualizado por getTouches() antes do processamento lógico.
|_history[]     | Mantém estado lógico anterior de cada ponto de toque (ativo, última posição, tempo). | Usado para determinar DOWN, MOVE e UP, evitando |“flutuações” por leitura rápida.
|_eventBuffer   | Buffer de eventos processados, que serão retornados ao usuário ou callbacks. | Contém evento lógico, posição transformada, transição (TOUCH_DOWN, MOVE, UP).

<b>Notas importantes</b>
- `_touchcount` → número de toques ativos atualmente.
- `_newtouch` → flag global que indica se há toques não processados.

### 2️⃣ Passo a passo do ProcessTouchEvents()

**A**. Loop principal por ponto de toque (for i = 0.._maxmultitouch-1)
1. Pega toque atual: curr = touchPoints[i]
2. Pega histórico: hist = _history[i]
3. Inicializa transição: trans = TOUCH_NONE
4. Verifica estado do toque atual:
   - Press ou Change → toque ativo
   - Release → toque liberado
   - Nenhum evento → possível timeout

**B**. Casos de evento

1. Toque novo (hist.active == false e curr.event == Press/Change)

|Passo               | Ação / Atualização |
|:-------------------|:-------------------|
|Detecta toque ativo | trans = TOUCH_DOWN |
|Atualiza histórico  | hist.active = true, hist.prev = curr, hist.lastSeen = now |
|Atualiza flags      | _touchcount++, _newtouch = true |
|Buffer de eventos   | Adiciona entrada com curr.x/y transformado via ApplyTransform() |

2. Toque em movimento (hist.active == true e curr.event == Press/Change)

|Passo                     | Ação / Atualização |
|:-------------------------|:-------------------|
|Calcula deslocamento      | dx =               |
|Verifica movimento mínimo | Se `dx > FT_TOUCH_DEBOUNCE_PX  |
|Aplica debounce temporal  | Se _debouncetouch == false ou delta > _transition_time_ms |
|Atualiza histórico        | hist.prev = curr, hist.lastSeen = now |
|Evento	                   | trans = TOUCH_MOVE |
|Buffer                    | Adiciona entrada processada |

3. Toque liberado (curr.event == Release)

|Passo                     | Ação / Atualização |
|:-------------------------|:-------------------|
|Verifica histórico ativo  |hist.active == true |
|Marca transição           |trans = TOUCH_UP    |
|Atualiza histórico        |hist.active = false, hist.prev = curr, hist.lastSeen = now |
|Atualiza flags            |_touchcount-- |
|Buffer                    |Adiciona entrada processada |

4. Nenhum evento → Timeout (curr.event != Press/Change/Release)

|Passo                     | Ação / Atualização |
|:-------------------------|:-------------------|
|Verifica histórico ativo  |hist.active == true |
|Calcula tempo inativo     |delta = now - hist.lastSeen |
|Timeout detectado         | delta > FT_TOUCH_TIMEOUT_MS → trans = TOUCH_UP, hist.active = false |
|Atualiza flags            |_touchcount--               |
|Buffer                    |Adiciona entrada processada |

### 3️⃣ Atualização final do buffer e flags

1. Cada trans != TOUCH_NONE → adiciona _eventBuffer.events[_eventBuffer.count]
2. Aplica ApplyTransform() para coordenadas X/Y (escala + espelhamento)
3. Incrementa _eventBuffer.count
4. Ao final, _newtouch = (_touchcount > 0)

### 4️⃣ Exemplo simulado (1 dedo)

```vbnet
Loop 1: dedo toca
curr.event = Press
hist.active = false
trans = TOUCH_DOWN
_eventBuffer: [DOWN @ (100,200)]
_touchcount = 1
_newtouch = true

Loop 2: dedo move
curr.event = Change
dx/dy > debounce
trans = TOUCH_MOVE
_eventBuffer: [DOWN @ (100,200), MOVE @ (105,205)]
_touchcount = 1

Loop 3: dedo solta
curr.event = Release
hist.active = true
trans = TOUCH_UP
_eventBuffer: [DOWN, MOVE, UP]
_touchcount = 0
_newtouch = false
```

### 5️⃣ Exemplo com multi-toque (2 dedos, _allowmultitouch = true)

```vbnet
Loop 1: dois dedos tocam
touchPoints[0].event = Press
touchPoints[1].event = Press
_eventBuffer: [DOWN @ d1, DOWN @ d2]
_touchcount = 2
_newtouch = true

Loop 2: movimento de ambos
touchPoints[0].event = Change
touchPoints[1].event = Change
_eventBuffer: [DOWN d1, DOWN d2, MOVE d1, MOVE d2]

Loop 3: dedo 1 solta
touchPoints[0].event = Release
touchPoints[1].event = Change
_eventBuffer: [DOWN d1, DOWN d2, MOVE d1, MOVE d2, UP d1, MOVE d2]
_touchcount = 1
_newtouch = true

Loop 4: dedo 2 solta
touchPoints[1].event = Release
_eventBuffer: [..., UP d2]
_touchcount = 0
_newtouch = false
```




