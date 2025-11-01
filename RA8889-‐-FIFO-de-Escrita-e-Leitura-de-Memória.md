# Entendendo o FIFO de Escrita e Leitura de Memória

As controladoras gráficas como a **RA8889** possuem pequenos buffers internos chamados FIFOs (First In, First Out), que servem como uma ponte entre o barramento de comunicação do microcontrolador (MPU/SPI) e a memória interna (SDRAM) usada para armazenar a imagem.

Esses FIFOs são essenciais para que a transferência de dados entre o host e a controladora ocorra de forma organizada, sem perda de dados, mesmo quando a velocidade de escrita/leitura do microcontrolador não coincide exatamente com o ritmo interno da controladora.

## 1. FIFO de Escrita (Host Memory Write FIFO)

O **FIFO de escrita** é utilizado quando o **host (ESP32, MCU, etc.) envia dados para a controladora**, seja para atualizar pixels, preencher regiões da memória de vídeo (SDRAM) ou enviar comandos gráficos. Esse FIFO funciona como um pequeno **buffer interno de transmissão**, armazenando temporariamente os dados enviados até que a controladora consiga gravá-los na SDRAM.

O controle desse FIFO é feito por dois bits importantes no **registrador de status (STSR)**:

<pre>
<b>Status Register (STSR)</b>

bit 7 - Host Memory Write FIFO Full
0: FIFO não está cheio
1: FIFO está cheio

bit 6 - Host Memory Write FIFO Empty
0: FIFO contém dados (não está vazio)
1: FIFO está vazio
</pre>

## 1.1. Bit “Empty” – FIFO vazio

Quando o bit “Empty” está em 1, significa que o FIFO foi totalmente processado e a controladora já gravou todos os dados na SDRAM. Nesse momento, o host pode alterar registradores (como endereços de janela ou comandos gráficos) sem risco de perder dados pendentes.

O datasheet observa:

> *When Memory Write FIFO is empty, MPU may write 8bpp data 64 pixels, or 16bpp data 32 pixels, 24bpp data 16 pixels directly.*

Isso mostra que o FIFO é **bastante pequeno**, com capacidade de cerca de **64 bytes** (no modo 8 bits), **64 pixels em 8bpp**, ou **32 pixels em 16bpp** — o que equivale a **64 bytes de buffer efetivo**. Em outras palavras, o host não pode simplesmente enviar dados indefinidamente. É necessário respeitar o estado do **FIFO** — Por isso, é importante **aguardar que ele esteja vazio** antes de trocar de contexto (como mudar o registrador de destino), garantindo que todos os dados foram efetivamente escritos.

O datasheet reforça isso na observação do registrador `REG[04h] Memory Data Read/Write Port (MRWDP)`:

> *If user write data to SDRAM user must make sure write FIFO is empty before he change register number or core task busy status bit becomes idle.*

Traduzindo:

> *Ao escrever dados para a SDRAM, o usuário deve garantir que o FIFO de escrita esteja vazio antes de mudar o registrador ou enquanto o núcleo estiver ocupado.*

Isso significa que, se você enviar dados e imediatamente alterar o registrador de endereço ou emitir outro comando gráfico, há risco de **dados ainda no FIFO não terem sido gravados na memória**, corrompendo a imagem ou travando o controlador. Em resumo, antes de alterar qualquer registrador, confirme que o FIFO esteje vazio.

## 1.2. Bit “Full” – FIFO cheio

O bit “Full” é o outro extremo do controle do FIFO. Quando o bit está em 1, significa que o buffer interno atingiu sua capacidade máxima e não pode receber novos dados no momento.

O datasheet diz:

> **Only when Memory Write FIFO is not full, MPU may write another one pixel.**

Ou seja:

- *0 (not full)*: ainda há espaço no FIFO → o host pode continuar enviando dados.
- *1 (full)*: FIFO saturado → o host deve parar de enviar e aguardar.

Quando o FIFO está cheio, a controladora ainda está transferindo os dados anteriores para a SDRAM. Escrever nesse momento pode gerar perda de dados, pixels incorretos ou até travar o controlador se o fluxo for contínuo sem pausas.








## 2. FIFO de Leitura (Host Memory Read FIFO)

O FIFO de leitura funciona no sentido oposto: é usado quando o host lê dados da memória da controladora (por exemplo, leitura de pixels).

O bit 5 do registrador de status, **Status Register (STSR)**, indica o estado do FIFO de leitura:

<pre>
<b>Status Register (STSR)</b>
bit 5 - Host Memory Read FIFO Full
0: FIFO não está cheio
1: FIFO está cheio
</pre>

Quando o FIFO está **cheio**, significa que a controladora já preencheu o buffer interno com os dados solicitados e o host pode lê-los sem esperar.
Da mesma forma, o tamanho é pequeno: cerca de **64 pixels em 8bpp, 32 em 16bpp, 16 em 24bpp**, o que também corresponde a um buffer de cerca de 64 bytes.

## 3. Implicações Práticas

- Controle de fluxo: O host deve monitorar os bits “empty” e “full” para evitar sobrecarga ou leitura prematura do FIFO.
- Sincronização: Antes de alterar registradores relacionados à área de escrita ou comandos gráficos, garanta que o FIFO esteja vazio.
- Desempenho: O tamanho reduzido do FIFO limita a taxa de transferência contínua. Por isso, em operações de alta taxa de atualização (como no flush do LVGL), é importante enviar dados em blocos (chunks) e esperar o FIFO liberar espaço entre cada bloco.
- Estabilidade: Ignorar o estado do FIFO pode causar falhas intermitentes e artefatos gráficos, pois dados podem ser perdidos ou sobrescritos internamente.
