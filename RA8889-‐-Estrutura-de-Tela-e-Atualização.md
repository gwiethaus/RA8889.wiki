# Estrutura de Tela e Atualização no RA8889

## 1. Introdução

O RA8889 é um controlador gráfico avançado capaz de gerenciar telas de alta resolução e grandes memórias de vídeo (SDRAM). Para aproveitar ao máximo suas capacidades, é essencial entender a sequência de operação de tela, a relação entre canvas, window, resolução, VRAM/SDRAM, e como os pixels são posicionados na memória.

## 2. Canvas, Screen e VRAM

### 2.1 Canvas

O canvas representa o framebuffer completo disponível na estrutura que compõe a VRAM/SDRAM do RA8889. Cada canvas possui um endereço inicial na SDRAM (pode ser definido por `CanvasImage_StartAddr()`) e um pitch fixo (definido por `CanvasImage_Width()`), que define o número de pixels por linha da memória.

O Pitch do canvas é um número de pixels que a memória considera por linha e não depende da resolução física da tela, mas sim da organização da memória. No entanto, é comum associar a resolução horizontal da tela com o pitch. 

Exemplo: Tela 800×480 → canvas width (pitch) = 800 pixels.


Observação: O pitch deve ser definido apenas uma vez na inicialização, não mudando durante a operação.
