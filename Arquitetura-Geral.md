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




