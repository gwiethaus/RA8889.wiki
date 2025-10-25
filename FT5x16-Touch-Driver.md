# Arquitetura Geral

## ⚙️ Fluxo do Sistema (Arquitetura da Leitura de Toque)

```text
+-----------------+
|   Hardware      |
|   FT5x16 Touch  |
+--------+--------+
         |
         v
+--------+--------+
|  getTouches()   | ← Lê dados crus do hardware via I2C
+--------+--------+
         |
         v
+--------+--------------+
| ProcessTouchEvents()  |
| - Analisa eventos     |
| - Debounce temporal   |
| - Debounce espacial   |
| - Atualiza histórico  |
+--------+--------------+
         |
         v
+--------+---------+
|   _eventBuffer   | ← Armazena eventos lógicos: DOWN, MOVE, UP
+--------+---------+
         |
         v
+--------+--------+
|    Poll()       | ← Atualiza buffer e dispara callback
+--------+--------+
         |
         v
+--------+--------+
| User Callback   | ← Recebe eventos já processados
+-----------------+
```

## ⚙️ Fluxo interno da função `ProcessTouchEvents()`

```text
  ┌──────────────────────────────────────────────────────┐
  │                 FT::ProcessTouchEvents()             │
  └──────────────────────────────────────────────────────┘
                         │
                         ▼
            ┌────────────────────────┐
            │ Marca o tempo atual    │
            │ now = millis()         │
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
          │   - Salva em _eventBuffer.events │
          │   - Aplica ApplyTransform()      │
          │   - _eventBuffer.count++         │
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

- touchPoints[i] → Leitura mais recente do hardware (valores crus vindos do controlador FT5x16).
- _history[i] → Armazena o último estado conhecido de cada ponto (ativo, posição, tempo).
- Debounce temporal (_transition_time_ms) → Evita que pequenas vibrações sejam interpretadas como movimento.
- Debounce espacial (FT_TOUCH_DEBOUNCE_PX) → Ignora microdeslocamentos de poucos pixels.
- _eventBuffer → Estrutura temporária que armazena os eventos já processados (TOUCH_DOWN, MOVE, UP...).
- Retorno final → O total de eventos gerados nesse ciclo (utilizado por Poll() para disparar callbacks).

## Descrição de Blocos

| Bloco                | Função              | Detalhes                                       |
|:---------------------|:--------------------|:-----------------------------------------------|
| Hardware             | Sensor FT5x16       | Detecta toques e envia coordenadas cru         |
| getTouches()         | Leitura I2C         | Lê registros de toque, limita multitouch       |
| ProcessTouchEvents() | Núcleo do driver    | Transforma coordenadas, aplica debounce, atualiza histórico, gera eventos lógicos|
| _eventBuffer         | Buffer de eventos   | Guarda eventos válidos do ciclo, usado por Poll() |
| Poll()               | Loop principal      | Atualiza buffer e dispara callback se habilitado  |
| User Callback        | Aplicação           | Recebe eventos transformados e processados        |

# Funções Principais

| Função                 | Parâmetro                      | Retorno | Descrição
|:-----------------------|:-------------------------------|:--------|-------------------------------------------------------------------------|
| Begin()                | uint8_t addr                   | bool    | Inicializa hardware, configura I2C, reset e registradores FT5x16        |
| Reset()                |                                | void    | Limpa touchPoints, _history e _eventBuffer                              |
| getTouches()           |                                | uint8_t | Lê toques crus do FT5x16, aplica limite de multitouch                   |
| PrrocessToucheEvents() |                                | uint8_t | Converte toques crus em eventos lógicos, aplica debounce e histórico    |
| Poll()                 |                                | void    | Atualiza buffer, dispara callback se habilitado                         |
| SampleTouch()          | uint8_t index, uint16_t* x, *y | bool    | Retorna coordenadas transformadas e consome o evento                    |
| EnableInterrupt()      | bool enable                    | bool    | Ativa/desativa interrupção de hardware                                  |
| AllowMultitouch()      | bool enable                    | void    | Habilita ou desabilita múltiplos toques                                 |
| setNumTouches          | uint8_t num                    | void    | Limita número de toques processados                                     |
| setDisplayArea         | uint16_t w, h                  | void    | Configura área lógica da tela                                           |
| setTouchArea           | uint16_t w, h, bool inverted   | void    | Configura área sensível e montagem invertida                            |

# Buffers e History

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

<b>Fluxo em ProcessTouchEvents()</b>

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

# Callback e Polling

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









