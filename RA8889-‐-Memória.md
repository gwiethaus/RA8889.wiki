## Desenhando Pixel na Tela

O RA8889 não fornece exatamente uma funcionalidade direta de imprimir pixel na tela como ocorre com registradores dedicados para desenhar circulos, elipses, quadrados, retângulos e triângulos, bastando apenas escrever em registradores específicos para esta finalidade. É possível desenhar pixel a pixel usando um *registrador 0x04, Memory Data Read/Write Port (MRWDP)** interno do chip, manipulando o endereço da memória de vídeo (GRAM) diretamente.

### 1️⃣ Entendendo a memória Gráfica GRAM/DSRAM do RA8889

O RA8889 tem GRAM (Graphics RAM) que é uma matriz de pixels. Para escrever pixel a pixel:
- Definir a profundidade de cores que será usado (color depth)
- Definir se o modo posicionamento de pixel é por coordenada (x,y) ou por endereço linear
- Definir a posição do pixel (X e Y) na tela.
- Definir a cor que será escrita.
- Usar o comando de escrita direta no GRAM ou DSRAM.

2️⃣ Registradores importantes para pixel individual
- REG CURH0 e CURH1 → Coordenada X do pixel.
- REG CURV0 e CURV1 → Coordenada Y do pixel.
- REG MRWDP → Onde você escreve os dados de cor do pixel.

Fluxo típico:
- Configura X e Y.
- Escreve a cor no registrador de RAM.
- O pixel é atualizado.
- O ponteiro interno vai arpa a próxima posição da tela
