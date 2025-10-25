# Arquitetura Geral

## Fluxo do Sistema

+-----------------+
|   Hardware      |
|  FT5x16 Touch   |
+--------+--------+
         |
         v
+--------+--------+
|  getTouches()   | <- Lê dados crus do hardware via I2C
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
|   _eventBuffer   | <- Armazena eventos lógicos: DOWN, MOVE, UP
+--------+---------+
         |
         v
+--------+--------+
|    Poll()       | <- Atualiza buffer e dispara callback
+--------+--------+
         |
         v
+--------+--------+
|  User Callback  | <- Recebe eventos já processados
+-----------------+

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













