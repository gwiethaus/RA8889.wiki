# Estrutura de Tela e Atualização no RA8889

## 1. Introdução

O RA8889 é um controlador gráfico avançado que possui memória própria interna permitindo gerenciar grandes telas em alta resolução e múltiplas páginas gráficas. Para aproveitar ao máximo suas capacidades, é essencial entender o papel de cada elemento e a sequência de operação de tela, a relação entre canvas, window, resolução, VRAM/SDRAM, e como os pixels são posicionados na memória envolvidos na geração da imagem.

- **Canvas** – área de memória (framebuffer) usada para armazenar os pixels.
- **Screen (tela)** – área física visível no display.
- **Window (janela ativa)** – região dentro do canvas na qual os pixels serão efetivamente atualizados.
- **VRAM (SDRAM)** – memória onde estão armazenadas todas as páginas e pixels.

<span align=center>
<img width="632" height="398" alt="Image" src="https://github.com/user-attachments/assets/f6ccac31-fb65-4de1-bcea-05ae45d124bd"/>
</span>

**Legenda:**
- **CVS_IMWTH**:      Canvas Image Width
- **CVS_SA**:         Canvas Start Adress
- **AW_WTH**:         Active Windows Width
- **AW_HT**:          Activ3e Window Height
- **AWUL_X, AWUL_Y**: Active Window Upper-left Corner X and Y

## 2. Canvas, Screen e VRAM

### 2.1 Canvas

A área de memória disponível para escrita é chamada de **"tela - canvas"**. Ela é definida por um endereço inicial linear e uma **largura (ou passo - stride)** por linha de varredura. O canvas é o **"framebuffer"** virtual completo disponível na estrutura que compõe a VRAM/SDRAM do RA8889. Ela define a organização dos dados de imagem na VRAM. Cada canvas possui um endereço inicial na SDRAM e um pitch fixo

- Um endereço base na SDRAM (definido por `CanvasImage_StartAddr()`)
- Uma largura de canvas (pitch) (definido por `CanvasImage_Width()`), que define quantos pixels formam uma linha da memória.

O Pitch do canvas é um número de pixels que a memória considera por linha e não depende da resolução física da tela, mas sim da organização da memória. No entanto, é comum associar a resolução horizontal da tela com o pitch. 

Exemplo: Tela 800×480 → canvas width (pitch) = 800 pixels.

> [!NOTE]
> Geralmente o pitch é definido apenas uma vez na inicialização do display, não mudando durante a operação.

O endereço e a largura devem ser múltiplos de 4, e a largura máxima é 8188. Por padrão, a tela começa no endereço 0 e tem a mesma largura da tela. Dentro da área da tela, há uma janela móvel que define a área exata onde o desenho será realizado.

### 2.2 Screen

O screen é a tela física exibida ao usuário. A resolução da tela (por exemplo, 800×480) determina o número de pixels visíveis na horizontal e na vertical. A partir da tela pode ser feita operações de leitura ou escrita na página ativa do canvas (endereço definido por `MainImage_StartAddress()`). O controlador calcula automaticamente o endereço de cada pixel a partir do endereço inicial, pitch e coordenadas X/Y do pixel.

### 2.3 2.3 VRAM (SDRAM)

O RA8889 possui memória SDRAM dedicada (geralmente de 16 MB interno) e é a principal memória do video. A VRAM pode ser dividida em várias páginas/camadas, cada uma correspondendo a um framebuffer completo, ou seja, ela armazena um ou mais canvas completos organizados em páginas. Assim, Cada página pode ocupar:

> 
> page_size = display_width × display_height × bytes_per_pixel
>
> Ex.: 800×480×2 bytes (RGB565) = 768 KB por página.
>

```less
Página 0: 0x000000 → 0x000BFFFF  (frame 1)
Página 1: 0x000C000 → 0x0017FFFF  (frame 2)
...
```

Cada página corresponde a uma imagem completa da tela (um canvas inteiro). Isso permite a VRAM implementar double buffering físico ou múltiplos canvas para animações, enquanto uma página é exibida a outra é desenhada e assim evitando-se flickering.

## 3. Pixels e Window (Janela Ativa)

### 3.1 Pixels

Cada pixel é armazenado através do uso de endereço ou por coordenada (x,y) na VRAM, dependendo do modo como foi configurado isso no registrador `0x5E (Color Depth of Canvas & Active Window (AW_COLOR))` bit 2. Os cálculos da posição do pixel em seu endereço real de memória de um pixel é realizado automaticamente como:

> 
> pixel_address = start_address + (y * pitch + x) * bytes_per_pixel
> 

onde:
- start_address → Canvas atual
- pitch → Largura do canvas em pixels
- x, y → Coordenadas do pixel dentro do canvas

## 3.2 Window (Janela Ativa)

A janela indica onde os dados gráficos serão desenhados no canvas. Somente os pixels dentro dessa área serão atualizados — o restante da VRAM permanece inalterado. A janela ativa (definidos por setWindow() que utiliza-se das funções  `ActiveWindow_XY()` e `ActiveWindow_WidhtHeight()`) define a região da tela que será atualizada. Essa região não precisa cobrir toda a tela, podendo ser apenas um retângulo. Ela está inserida dentro da área do canvas. O controlador garante que pixels desenhados dentro da janela sejam mapeados corretamente para a VRAM, usando o endereço inicial e pitch.

| Situação                           | Efeito                                       |
|:-----------------------------------|:---------------------------------------------|
| Window dentro da tela              | Pixels atualizados normalmente               |
| Window maior que a tela            | Parte fora da tela é descartada              |
| Window menor que área desenhada    | Pixels fora da janela são ignorados          |
| Window fora do canvas              | Endereço inválido → comportamento indefinido |

## 3.3 Comportamentos e consequências de Canvas e Window

|**Situação**	                         | **Efeito**                                                                                    |
|:---------------------------------------|:----------------------------------------------------------------------------------------------|
|Canvas maior que a tela                 | Memória extra não visível; útil para scrolling ou múltiplos buffers                           |
|Canvas menor que a tela                 | Pixels fora do canvas podem sobrescrever memória inválida → comportamento indefinido          |
|Window maior que a área de atualização  | Pixels fora da tela são descartados automaticamente pelo RA8889                               |
|Window menor que a posição do pixel     | Pixels fora da janela ativa não serão escritos; útil para otimização parcial de atualização   |


**Canvas maior que a tela**
- A tela exibe apenas uma parte do canvas (área visível).
- Útil para scroll, panoramas ou armazenar múltiplas janelas em uma mesma imagem.
- O deslocamento da tela pode ser alterado dinamicamente.

**Canvas menor que a tela**
- Parte da tela não é mapeada a pixels válidos → imagem incompleta ou cor residual.
- Deve ser evitado.

**Window fora do canvas**
- Pixels enviados fora da área válida podem sobrescrever outras regiões da VRAM.
- Em alguns casos, o RA8889 simplesmente ignora os dados.

**Janela menor que área desenhada**
- Apenas os pixels dentro da área ativa são realmente escritos.
- Permite atualizações parciais otimizadas (ex.: integração com LVGL).

# 4. Sequência de atualização de tela

**1. Inicialização do canvas**
- Define o endereço inicial (`CanvasImage_StartAddr()`) e o pitch (`CanvasImage_Width()`).
- Configura a resolução do framebuffer conforme a tela física.

**2. Definição da página ativa**
   - `MainImage_StartAddress()` aponta para a página da VRAM que será exibida no momento.
   - Permite implementar double buffer: Página A: exibida e Página B: desenhada

**3. Definição da janela ativa**
   - ActiveWindow_XY(x, y) define o canto superior esquerdo da região de atualização.
   - ActiveWindow_WidhtHeight(width, height) define o tamanho da área a ser atualizada.

**4. Escrita de pixels**
   - Cada pixel do buffer (LVGL ou outro) é enviado para a VRAM dentro da janela ativa.
   - O controlador calcula automaticamente o endereço baseado em start_address e pitch.

**5. Troca de página (opcional)**
   - Para double buffering: após desenhar no back buffer, alterar com uso de `MainImage_StartAddress()` para exibir a nova página.
   - O antigo buffer passa a ser o back buffer da próxima atualização.

Um diagrama pode ser desenhado para melhor entendimento das sequências necessárias para o desenho de pixel na tela como disposto abaixo.

```text
+----------------------------------------+
|               SCREEN                   |  ← área visível (ex: 800×480)
|----------------------------------------|
|          canvas (framebuffer)          |  ← pode ser maior (ex: 1024×480)
|----------------------------------------|
|             janela ativa               |  ← área definida para escrita
|----------------------------------------|
|                pixels                  |  ← dados armazenados sequencialmente
+----------------------------------------+
|                 VRAM                   |  ← memória SDRAM contendo todas as páginas
+----------------------------------------+
```

## 5. Boas práticas

- **Canvas width**: definir uma vez na inicialização, igual à largura da tela ou do framebuffer.
- **Window**: sempre definir antes de enviar pixels. Pode ser parcial ou total.
- **Double buffer**: alternar páginas para evitar flicker e tearing.
- **Memória suficiente**: calcular MEMORY_SIZE / (width * height * bytes_per_pixel) para saber o número de páginas disponíveis.
- **Evitar** sobrescrever pixels fora da janela ativa.

## 6. Integração com LVGL

O LVGL já fornece buffers de desenho e um flush callback. 

No flush callback: é chamado a função `setWindow()` com a área que o LVGL quer atualizar em seguida, enviar pixels para a página atual do RA8889. Do final da operação do flush callback deve ser chamado lv_disp_flush_ready().

Para double buffering: pode se Alternar `_current_page` variável da classe do RA8889 protegida que interage para a próxima página (esta variavel está funcionalziada dentro de setWindow()) após cada flush. Assim, o LVGL pode desenhar no próximo buffer enquanto o controlador mostra a página atual.

## 7. Conclusão

O fluxo de atualização de tela no RA8889 é estruturado de forma inteligente e eficiente, combinando três elementos fundamentais: o canvas, a janela ativa e o controle de páginas. O canvas, configurado na VRAM com um pitch fixo definido apenas uma vez, representa a base do framebuffer onde todos os pixels da imagem são armazenados. Sobre esse canvas, o sistema define uma janela ativa, que delimita a região onde as operações de escrita serão realizadas, permitindo atualizações parciais da tela sem a necessidade de redesenhar toda a imagem.

Além disso, o RA8889 permite o uso de múltiplas páginas na VRAM, o que viabiliza o double buffering. Nessa técnica, enquanto uma página é exibida no display, outra é usada pelo sistema (como o LVGL ou qualquer outra biblioteca gráfica) para desenhar o próximo frame. Quando o novo conteúdo está pronto, o controlador simplesmente alterna o endereço base da imagem exibida, resultando em uma transição instantânea e sem cintilação (flicker).

Todo o processo de endereçamento e mapeamento de pixels é tratado automaticamente pelo controlador, que calcula internamente a posição correta de cada pixel dentro da memória de vídeo. Dessa forma, o RA8889 proporciona um gerenciamento de tela eficiente, com atualização suave, alto desempenho e suporte natural a animações complexas e interfaces gráficas modernas.

