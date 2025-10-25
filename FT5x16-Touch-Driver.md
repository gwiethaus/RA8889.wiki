Este repositório contém o driver completo para controladores de tela de toque capacitiva FT5x06 / FT5x16, projetado para uso em microcontroladores como ESP32 e AVR Arduino Uno/Pro mini/mini/nano (ATmega328), Arduino Mega (ATmega2560), Arduino Duo (SAM3X8E que é um Chips ARM Cortex M3).

## Visão Geral

- Suporta toque simples e multitouch.
- Gerenciamento de eventos cru e eventos lógicos.
- Debounce temporal e espacial configurável.
- Transformação de coordenadas para telas invertidas ou com escala.
- Callback de usuário para eventos de toque processados.
- Interrupções de sistema

## Instalação

Copie os arquivos `.h` e `.cpp` para seu projeto Arduino/ESP32. Inclua no código:

```cpp
#include "FT.h"
```

<b>Exemplo de Uso</b>

```cpp
FT touch(21, 22, 23, 18); // SDA, SCL, INT, RST
void setup() {
touch.Begin();
touch.setDisplayArea(800, 480);
touch.AllowMultitouch(true);
}

void loop() {
    touch.Poll(); // Atualiza eventos
    uint16_t x, y;
    if (touch.SampleTouch(1, &x, &y)) {
        Serial.printf("Toque detectado: x=%u, y=%u\n", x, y);
    }
}
```

# Arquitetura Geral

## ⚙️ Fluxo do Sistema (Arquitetura da Leitura de Toque)

```text
┌─────────────────┐
|   Hardware      |
|   FT5x16 Touch  |
└─────────────────┘
         |
         ▼
┌─────────────────┐
|  getTouches()   | ← Lê dados crus do hardware via I2C
└─────────────────┘
         |
         ▼
┌───────────────────────┐
| ProcessTouchEvents()  |
| - Analisa eventos     |
| - Debounce temporal   |
| - Debounce espacial   |
| - Atualiza histórico  |
└───────────────────────┘
         |
         ▼
┌──────────────────┐
|   _eventBuffer   | ← Armazena eventos lógicos: DOWN, MOVE, UP
└──────────────────┘
         |
         ▼
┌─────────────────┐
|    Poll()       | ← Atualiza buffer e dispara callback
└─────────────────┘
         |
         ▼
┌─────────────────┐
| User Callback   | ← Recebe eventos já processados
└─────────────────┘
```

💬 <b>Explicação resumida<b/>

|Etapa                      | Função / Módulo       | Descrição detalhada                            |
|:--------------------------|:----------------------|:-----------------------------------------------|
|1️⃣ Hardware                | FT5x16 | Controlador de toque capacitivo que comunica via barramento I2C, fornecendo posições brutas (x, y) e o número de toques detectados. |
|2️⃣ getTouches()            | Driver de leitura     | Lê os registros do FT5x16 e preenche o vetor interno touchPoints[] com dados crus, sem interpretação lógica. |
|3️⃣ ProcessTouchEvents()    | Núcleo lógico         | Converte dados crus em eventos lógicos (TOUCH_DOWN, TOUCH_MOVE, TOUCH_UP). Aplica filtros de debounce temporal e espacial, atualiza o _history[], e grava os resultados no _eventBuffer. |
|4️⃣ _eventBuffer            | Buffer de eventos     | Estrutura intermediária que armazena apenas os eventos válidos e já transformados. É lido pelo sistema principal ou pelo Poll(). |
|5️⃣ Poll()                  | Camada de aplicação   | Coordena a leitura completa do ciclo: limpa o buffer anterior, chama getTouches(), processa eventos e, se houver callback habilitado, dispara um evento por toque detectado. |
|6️⃣ User Callback           | Aplicação do usuário  | Função definida externamente que recebe cada evento processado (ex: para atualizar uma interface gráfica, acionar botões, etc). |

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









