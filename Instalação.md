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
