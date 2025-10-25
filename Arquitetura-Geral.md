### Arquitetura Geral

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








