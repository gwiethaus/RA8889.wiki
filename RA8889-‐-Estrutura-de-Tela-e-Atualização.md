# Estrutura de Tela e Atualização no RA8889

## 1. Introdução

O RA8889 é um controlador gráfico avançado capaz de gerenciar telas de alta resolução e grandes memórias de vídeo (SDRAM). Para aproveitar ao máximo suas capacidades, é essencial entender a sequência de operação de tela, a relação entre canvas, window, resolução, VRAM/SDRAM, e como os pixels são posicionados na memória.

## 2. Canvas, Screen e VRAM

### 2.1 Canvas

O canvas representa o framebuffer completo disponível na estrutura que compõe a VRAM/SDRAM do RA8889. Cada canvas possui um endereço inicial na SDRAM (pode ser definido por `CanvasImage_StartAddr()`) e um pitch fixo (definido por `CanvasImage_Width()`), que define o número de pixels por linha da memória.

O Pitch do canvas é um número de pixels que a memória considera por linha e não depende da resolução física da tela, mas sim da organização da memória. No entanto, é comum associar a resolução horizontal da tela com o pitch. 

Exemplo: Tela 800×480 → canvas width (pitch) = 800 pixels.

> [!NOTE]
> Geralmente o pitch é definido apenas uma vez na inicialização do display, não mudando durante a operação.

### 2.2 Screen

O screen é a tela física exibida ao usuário. A resolução da tela (por exemplo, 800×480) determina o número de pixels visíveis na horizontal e na vertical. A partir da tela pode ser feita operações de leitura ou escrita na página ativa do canvas (endereço definido por `MainImage_StartAddress()`). O controlador calcula automaticamente o endereço de cada pixel a partir do endereço inicial, pitch e coordenadas X/Y do pixel.

### 2.3 2.3 VRAM (SDRAM)

O RA8889 possui memória SDRAM dedicada (geralmente de 16 MB interno). A VRAM pode ser dividida em várias páginas/camadas, cada uma correspondendo a um framebuffer completo. Assim, Cada página pode ocupar:

> 
> page_size = display_width × display_height × bytes_per_pixel
>
> Ex.: 800×480×2 bytes (RGB565) = 768 KB por página.
>

A VRAM permite, desta forma, implementar double buffering físico ou múltiplos canvas para animações, sem flickering. 

## 3. Pixels e Window (Janela Ativa)

### 3.1 Pixels

Cada pixel é armazenado através do uso de endereço ou por coordenada x,y na VRAM, dependendo do modo como foi configurado isso no registradore 0x5E (Color Depth of Canvas & Active Window (AW_COLOR)) bit 2. Os cálculos da posição do pixel em seu endereço real de memória de um pixel é realizado automaticamente como:

>
> pixel_address = start_address + (y * pitch + x) * bytes_per_pixel
>

onde:
- start_address → Canvas atual
- pitch → Largura do canvas em pixels
- x, y → Coordenadas do pixel dentro do canvas

## 3.2 Window (Janela Ativa)

A janela ativa (`ActiveWindow_XY()` e `ActiveWindow_WidhtHeight()`) define a região da tela que será atualizada. Essa região não precisa cobrir toda a tela, podendo ser apenas um retângulo. Ela está inserida dentro da área do canvas. O controlador garante que pixels desenhados dentro da janela sejam mapeados corretamente para a VRAM, usando o endereço inicial e pitch.

## 3.3 Consequências de definições incorretas de Canvas e Window

|Situação	                         | Efeito                                                                                        |
|:---------------------------------------|:----------------------------------------------------------------------------------------------|
|Canvas maior que a tela                 | Memória extra não visível; útil para scrolling ou múltiplos buffers                           |
|Canvas menor que a tela                 | Pixels fora do canvas podem sobrescrever memória inválida → comportamento indefinido          |
|Window maior que a área de atualização  | Pixels fora da tela são descartados automaticamente pelo RA8889                               |
|Window menor que a posição do pixel     | Pixels fora da janela ativa não serão escritos; útil para otimização parcial de atualização   |

# 4. Sequência de atualização de tela

**1. Inicialização do canvas**
- Define o endereço inicial (`CanvasImage_StartAddr()`) e o pitch (`CanvasImage_Width()`).
- Configura a resolução do framebuffer conforme a tela física.

**2. Definição da página ativa**
   - `MainImage_StartAddress()` aponta para a página da VRAM que será exibida no momento.
   - Permite implementar double buffer: Página A: exibida e Página B: desenhada

3. Definição da janela ativa
   - ActiveWindow_XY(x, y) define o canto superior esquerdo da região de atualização.
   - ActiveWindow_WidhtHeight(width, height) define o tamanho da área a ser atualizada.

4. Escrita de pixels
   - Cada pixel do buffer (LVGL ou outro) é enviado para a VRAM dentro da janela ativa.
   - O controlador calcula automaticamente o endereço baseado em start_address e pitch.

5. Troca de página (opcional)
   - Para double buffering: após desenhar no back buffer, alterar com uso de `MainImage_StartAddress()` para exibir a nova página.
   - O antigo buffer passa a ser o back buffer da próxima atualização.

