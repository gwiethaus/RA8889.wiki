# FIFO (First In, First Out) 

É um buffer interno que serve para armazenar dados temporariamente em ordem de chegada. Nos controladores gráficos da série RA887x/RA8889, essa FIFO é usada para intermediar transferências de dados entre o barramento SPI Master e os blocos internos do chip (como o motor BTE – BitBLT Engine). A ideia é evitar que o fluxo de dados contínuo seja interrompido ou que o chip fique esperando byte a byte: a FIFO absorve as rajadas de dados e entrega de forma contínua ao motor gráfico.

**FIFO do BTE / Graphic Engine**
- É um bloco de RAM FIFO de verdade
- Com dezenas de bytes (ex.: 64 bytes)
- Alimenta as operações internas de:
  - BitBLT
  - Fills
  - Copy / Move
  - ROP
  - Operações de área

## 🔄 Função da FIFO com SPI Master e a BTE (BitBLT Engine)

Quando o RA8889 lê pixels, fontes ou caracteres de uma memória Flash externa via SPI Master os dados entram na FIFO. O motor BTE, por exemplo, consome esses dados da FIFO para realizar operações gráficas (copiar blocos, desenhar caracteres, preencher áreas). Desta forma, garante eficiência e sincronização entre a velocidade do SPI externo e a lógica interna do RA8889.

## 🖥️ Memória de display (ou framebuffer)

O framebuffer (memória de vídeo interna ou externa que guarda os pixels da tela) é acessado diretamente pelo controlador gráfico. Assim, o RA8889 possui controladores dedicados para leitura/escrita dessa memória, que alimentam o painel LCD/TFT. A FIFO não é usada para esse acesso contínuo ao framebuffer e o acesso ao framebuffer é feito por controladores de memória especializados, que garantem o refresh da tela. 

A FIFO é mais voltada para transferências de dados gráficos vindos de fora (via SPI Master) ou para operações internas do BTE.

# Entendendo o FIFO de Escrita e Leitura de Memória

As controladoras gráficas como a RA8889 possuem pequenos buffers internos chamados FIFOs (First In, First Out). Esses buffers funcionam como uma ponte entre os dados recebidos (via barramento do microcontrolador ou via SPI Master) e os blocos internos da controladora, como o motor gráfico BTE (BitBLT Engine).

A interface SPI Master permite que o chip acesse memórias externas, como Flash que armazena caracteres, gráficos e ícones, sem depender do microcontrolador. Os dados lidos entram na FIFO e são processados pelo BTE para operações gráficas (cópia de blocos, renderização de fontes, etc.).

A FIFO não é usada para o acesso contínuo ao framebuffer (SDRAM) que alimenta o display. Esse acesso é feito por controladores dedicados de memória. A função da FIFO é garantir que transferências de dados gráficos ocorram de forma organizada e sem perdas, mesmo quando há diferença de velocidade entre a origem dos dados (MCU ou Flash externa) e o processamento interno da controladora.

```text
                ┌───────────────────────┐
                │         MCU           │
                │  (Microcontrolador)   │
                └─────────┬─────────────┘
                          │  SPI Slave
                          ▼
              ┌─────────────────────────┐
              │         RA8889          │
              │  ┌───────┐ ┌─────────┐  │
              │  │ FIFO  │ │   BTE   │  │
              │  └───────┘ └─────────┘  │
              │           │             │
              │           ▼             │
              │  Controlador de Memória │
              │  de Vídeo (Framebuffer) │
              └─────────┬───────────────┘
                        │
        ┌───────────────┴───────────────┐
        │                               │
  SPI Master                        Framebuffer
(Flash externa)                  (Memória de vídeo)
        │                               │
        ▼                               ▼
┌─────────────────┐             ┌─────────────────┐
│ Memória Flash   │             │ Display LCD/TFT │
│ (imagens, fontes│             │                 │
│  caracteres)    │             │                 │
└─────────────────┘             └─────────────────┘
```

### 🔎 Explicação do fluxo

- MCU → RA8889 (SPI Slave): a MCU envia comandos para o RA8889.
- RA8889 → Flash externa (SPI Master): o RA8889 busca dados gráficos (imagens, fontes) usando sua interface SPI Master. Esses dados passam pela FIFO e são processados pelo BTE.
- RA8889 → Framebuffer → Display: o controlador de memória de vídeo do RA8889 alimenta diretamente o display LCD/TFT com os pixels armazenados no framebuffer.
- FIFO: funciona como um buffer temporário para dados vindos da Flash, não para o refresh contínuo do display.

Assim pode-se ver claramente que a FIFO está ligada ao caminho SPI Master + BTE, enquanto o framebuffer é acessado diretamente pelo controlador de vídeo para atualizar a tela.

## 1. FIFO de Escrita (Host Memory Write FIFO)

O **FIFO de escrita** é utilizado quando o **host (ESP32, MCU, etc.) envia dados para a controladora**, seja para atualizar pixels, preencher regiões da memória de vídeo (SDRAM) ou enviar comandos gráficos (por exemplo que vão definir a BTE). Esse FIFO funciona como um pequeno **buffer interno de transmissão**, armazenando temporariamente os dados enviados até que a controladora consiga gravá-los na SDRAM.

O controle desse FIFO é feito por dois bits no **registrador de status (STSR)**:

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

Isso significa que, se você enviar dados e imediatamente alterar o registrador de endereço ou emitir outro comando gráfico, há risco de **dados ainda no FIFO não terem sido gravados na memória**, corrompendo a imagem ou travando o controlador. Em resumo, antes de alterar qualquer registrador, confirme que o FIFO esteja vazio.

A função protegida `Wait_WriteFIFO_Empty(void)` é utilizada para este fim. Ela executa um estado de espera até que a FIFO esteja vazia.

## 1.2. Bit “Full” – FIFO cheio

O bit “Full” é o outro extremo do controle do FIFO. Quando o bit está em 1, significa que o buffer interno atingiu sua capacidade máxima e não pode receber novos dados no momento.

O datasheet diz:

> *Only when Memory Write FIFO is not full, MPU may write another one pixel.*

Ou seja:

- **0 (not full)**: ainda há espaço no FIFO → o host pode continuar enviando dados.
- **1 (full)**: FIFO saturado → o host deve parar de enviar e aguardar.

Quando o FIFO está cheio, a controladora ainda está transferindo os dados anteriores para a SDRAM. Escrever nesse momento pode gerar perda de dados, pixels incorretos ou até travar o controlador se o fluxo for contínuo sem pausas.

A função protegida `Wait_WriteFIFO_NotFull(void)` é utilizada para este fim. Ela executa um estado de espera até que a FIFO não estija mais cheia cheia.

## 1.3. Comportamento prático e controle de fluxo

O FIFO interno da controladora é muito menor do que o volume de dados normalmente enviado para atualizar a tela. Por isso, o host precisa implementar algum tipo de controle de fluxo (flow control). Isso pode ser feito de duas formas:

- **Polling direto**: ler o registrador de status e só enviar novos dados enquanto o bit FULL = 0.
- **Envio em blocos (chunked)**: dividir os dados em pequenos blocos (ex: 16 ou 32 pixels por vez) e aguardar alguns microssegundos entre blocos para permitir o esvaziamento do FIFO.

Essa estratégia evita congestionamento e garante que o barramento opere de forma confiável, mesmo em altas frequências de SPI ou em transferências de grandes áreas de pixels.

## 1.4. Resumo visual do funcionamento

|Estado do FIFO            | Bit FULL | Bit EMPTY | Situação                    | Ação recomendada                                    |
|:-------------------------|:--------:|:---------:|:----------------------------|:----------------------------------------------------|
|FIFO vazio                | 0        | 1         | Nenhum dado pendente        |Pode trocar registrador ou iniciar nova escrita      |
|FIFO parcialmente ocupado | 0        | 0         | Dados sendo processados     |Pode continuar escrevendo enquanto não estiver cheio |
|FIFO cheio                | 1        | 0         | Sem espaço disponível       |Parar escrita e aguardar liberar espaço              |

## 1.5. Em resumo

O **FIFO de escrita** age como um **tampão entre o microcontrolador e a SDRAM do display*. Ele precisa ser respeitado para evitar que dados sejam corrompidos ocasionando travamentos. Desta forma, esteja ciente de que:

- Escrever apenas quando o FIFO não estiver cheio (FULL = 0)
- Alterar registradores apenas quando o FIFO estiver vazio (EMPTY = 1)

Essa simples regra garante comunicação estável, previsível e segura entre o MCU e o display, especialmente em operações gráficas de alta velocidade.

## 2. FIFO de Leitura (Host Memory Read FIFO)

O **FIFO de leitura** é o buffer interno usado quando o host precisa ler dados da memória da controladora, por exemplo, para verificar o conteúdo de um pixel, capturar uma área da tela ou fazer operações de cópia. Assim como no **FIFO de escrita**, a controladora usa dois bits no registrador de status (STSR) para indicar o estado desse buffer:

<pre>
<b>Status Register (STSR)</b>

bit 5 - Host Memory Read FIFO Full
0: FIFO não está cheio
1: FIFO está cheio

bit 4 - Host Memory Read FIFO Empty
0: FIFO contém dados (não está vazio)
1: FIFO está vazio
</pre>

## 2.1. Bit “Full” – FIFO cheio

Quando o bit “Full” está em 1, significa que o **FIFO de leitura já está carregado com dados válidos**, prontos para serem lidos pelo host.

O datasheet explica:

> *When Memory Read FIFO is full, MPU may read 8bpp data 64 pixels, or 16bpp data 32 pixels, 24bpp data 16 pixels directly.*

Ou seja, o buffer contém:
- 64 pixels em 8bpp, ou
- 32 pixels em 16bpp, ou
- 16 pixels em 24bpp,

Isso representa cerca de 64 bytes de dados — a mesma profundidade existente no **FIFO de escrita**. Nesse estado, o host pode realizar leituras sucessivas sem esperar, até que o FIFO seja esvaziado.

## 2.2. Bit “Empty” – FIFO vazio

O bit **“Host Memory Read FIFO empty”** (bit 4) indica quando o FIFO está vazio, ou seja, não há mais dados disponíveis para leitura.

- **0 (not empty)**: ainda há dados disponíveis — o host pode continuar lendo.
- **1 (empty)**: todos os dados foram lidos — o host deve aguardar até que o controlador preencha o FIFO novamente a partir da SDRAM.

Em outras palavras, enquanto o FIFO estiver vazio, o MCU não deve tentar ler, pois os dados ainda não foram preparados internamente pela controladora.

## 2.3. Como o fluxo de leitura funciona

1. O host envia um comando de leitura para um endereço específico da SDRAM.
2. A controladora busca os dados internamente e preenche o FIFO de leitura.
3. Quando o FIFO fica cheio (bit FULL = 1), o host pode começar a ler os bytes/pixels.
4. A cada leitura, o FIFO vai sendo esvaziado.
5. Quando o FIFO fica vazio (bit EMPTY = 1), o host deve aguardar até que novos dados sejam transferidos para o buffer.

Esse mecanismo garante que as leituras ocorram no ritmo correto, mesmo que o acesso interno à SDRAM seja mais lento que o barramento externo (SPI/MPU).

## 2.4. Tabela de estados do FIFO de leitura

|Estado do FIFO               | Bit FULL | Bit EMPTY | Situação                                    | Ação recomendada                      |
|:----------------------------|:--------:|:---------:|:--------------------------------------------|:--------------------------------------|
|FIFO vazio                   |0         | 1         | Nenhum dado disponível                      | Aguardar novos dados serem carregados |
|FIFO parcialmente preenchido |0         | 0         | Dados sendo carregados ou parcialmente lidos| Pode continuar lendo se houver dados  |
|FIFO cheio                   |1         | 0         | Dados prontos para leitura                  | Ler até o FIFO começar a esvaziar     |

## 2.5. Considerações práticas

- **Não ler prematuramente**: se o FIFO estiver vazio, o dado retornado pode ser inválido.
- **Evitar estouro**: se a leitura for mais lenta que o preenchimento, o FIFO pode ser recarregado internamente e sobrescrever dados anteriores — portanto, ler de forma contínua e no ritmo do controlador.
- **Sincronização**: para leituras repetidas, verificar os bits FULL/EMPTY evita leituras incorretas ou travamentos.
- **Capacidade reduzida**: o FIFO é pequeno, portanto leituras de áreas grandes devem ser feitas em blocos, respeitando o tempo de recarga entre cada bloco.

## 3. Implicações Práticas

- **Controle de fluxo**: O host deve monitorar os bits “empty” e “full” para evitar sobrecarga ou leitura prematura do FIFO.
- **Sincronização**: Antes de alterar registradores relacionados à área de escrita ou comandos gráficos, garanta que o FIFO esteja vazio.
- **Desempenho**: O tamanho reduzido do FIFO limita a taxa de transferência contínua. Por isso, em operações de alta taxa de atualização (por exemplo, com uso no callback flush_cb do LVGL), é importante enviar dados em blocos (chunks) e esperar o FIFO liberar espaço entre cada bloco.
- **Estabilidade**: Ignorar o estado do FIFO pode causar falhas intermitentes e artefatos gráficos, pois dados podem ser perdidos ou sobrescritos internamente.


## 4. Uso eficiente do FIFO e impacto no desempenho

 
> **Resumo**: Ao encher o FIFO de escrita até sua capacidade máxima (64 bytes) e enviar dados em blocos contínuos, observamos uma redução do tempo de desenho de **436 ms** para **55 ms** ao atualizar **1/5 da tela de (800 x 480 x 2bbp)** — um ganho de ≈ **7.75×**.
> Essa otimização demonstra claramente que o desempenho prático do controlador é fortemente limitado pelo tamanho do FIFO e pelo controle de fluxo do host.

### O que foi feito

- Em vez de enviar pixels um a um com esperas entre cada envio, o firmware passa a preencher o FIFO até 64 bytes por vez (o limite documentado) e só então aguarda o FIFO liberar espaço para o próximo bloco.

- Essa estratégia mantém o pipeline do controlador mais contínuo, reduzindo latência por transação e overhead de comandos/handshake.

> Percebendo que os MCU da linha AVR como (Arduino Uno, Mega 2560, por exemplo) não possuem DMA interno para transferência via SPI o que torna mais lento em comapração a transferência em volumes realziados pelo DMA de um ESP32 S2/S3/C3 e outros.

### Por que funciona

O FIFO atua como um tampão entre o barramento do MCU e a SDRAM do controlador. Preenchê-lo maximiza a utilização do barramento externo e minimiza o tempo perdido em trocas de contexto.

Como o FIFO é pequeno, o ganho vem de reduzir a frequência com que o MCU precisa interromper o fluxo para checar/esperar o esvaziamento.

### Medida prática

- Antes 750 ms para 1/5 da tela (sem DMa e código mal dimenionado com muitos overhead devido as transações e uso de CS=0, Cs=1 pra cada transferencia de byte). 
- Antes: 426 ms para 1/5 da tela (sem uso de DMA, otimização Otimizado com bloqueio de transação e CS assumindo um apenas no inicio e fim do bloco de transferência). Novas funções foram melhoradas para efeito como StartWrite(), EndWrite(), LockBus() e UnlockBus()
- Depois: 55 ms para 1/5 da tela (com uso de DMA).
- Fator de melhoria: ≈ 7.75×.

### Sugestão para futuras versões (ex.: RA8890)

- Aumentar a profundidade do FIFO permitiria enviar blocos maiores por interrupção, reduzindo ainda mais overhead por transação e melhorando throughput em operações de alto volume (ex.: emprego do flushs do LVGL, transferências de imagens).
- Recomenda-se ao fabricante considerar opções configuráveis (p. ex. FIFO ajustável por firmware) ou modos burst maiores para aplicações que usam MCUs rápidos.

### Trade-offs e observações

FIFO maiores melhoram o throughput, mas geral algumas desvantagens como:
- Aumento da área de silício e consumo de energia do chip;
- Exige lógica adicional para gerenciamento de buffer e consistência;
- Pode aumentar a latência para certas operações se mal projetado (por exemplo, se o controlador priorizar grandes bursts sobre tarefas de tempo real).

Portanto, um compromisso prudente é oferecer um FIFO moderadamente maior (por exemplo, 256–512 bytes) e/ou um modo “burst” ativável por registro para sistemas que realmente precisam de alto throughput.

### Código de Teste

O código a seguir está integrado na biblioteca do driver para gerenciar o RA8889. Aqui é descrito o funcionamento do código de sua parte principal que foi utilizada nos testes.

```c++
void RA8889::WritePixels(const void* color_buffer,
                         uint32_t num_pixels,
                         bool auto_increment
                         ) 
{
  if(!auto_increment) GotoPixel_XY(0, 0);      // Posição inicial

  // Determina quantos pixels cabem em um FIFO do RA8889
  uint8_t bytesPerPixel = _bpp/8;                              //bytes por pxiel baseado no bits per pixel (8/16/24)
  uint8_t size_pixel = bytesPerPixel == 3 ? 4 : bytesPerPixel; //Se for 24 bpp (3 bytes/pixel), arredondar para 4 mantendo alinhamento SPI/DMA.

  uint32_t pixelsPerChunk = RA8889_FIFO_SIZE / size_pixel;     //numero de pixels que cabem no FIFO
  uint32_t bytesPerChunk = pixelsPerChunk * bytesPerPixel;     //quantos bytes por chunck ira ocupar

  uint32_t pixelsSent = 0;
  const uint8_t* ptr = static_cast<const uint8_t*>(color_buffer); 

  uint32_t pixelsRemaining = 0;
  uint32_t thisChunk = 0;
  uint32_t bytesThisChunk = 0;
  uint16_t i = 1;
  
  _bus->CmdWrite(REG_MRWDP);                   // Memory Data Read/Write Port
  uint32_t t0 = millis();                      //Tempo de inicial para desemepnho

  while (pixelsSent < num_pixels) {
    // Calcula quantos pixels ainda restam
    pixelsRemaining = num_pixels - pixelsSent;         //pixel restantes depois que enviou algo
    thisChunk = (pixelsRemaining < pixelsPerChunk) ? pixelsRemaining : pixelsPerChunk;
    bytesThisChunk = thisChunk * bytesPerPixel;

    
    // Envia bloco de pixels via SPI (rápido)
    _bus->LockBus();
    _bus->WriteBytes(ptr, bytesThisChunk);
    _bus->UnlockBus();

    ptr += bytesThisChunk;
    pixelsSent += thisChunk;

    // Espera FIFO liberar antes do próximo bloco
    Wait_WriteFIFO_NotFull();
   }
   Serial.printf("Envio DrawPixels() em %u ms\n", millis() - t0);    

}
```

#### Ciclo dos valores que assume as variáveis etapa

Valores iniciais de partida:
| Variável               | Valor       |
|:-----------------------|:-----------:|
| num_pixels             | 65          |
| bytesPerPixel          | 2           |
| size_pixel             | 2           |
| pixelsPerChunk         | 32          |
| RA8889_FIFO_SIZE       | 64          |
| pixelsRemaining        | 0           |
| thisChunk              | 0           |
| bytesThisChunk         | 0           |

Acompanhamneto no loop:
| Variável          | Ciclo 1     | Ciclo 2     | Ciclo 3     |
|:------------------|:-----------:|:-----------:|:-----------:|      
| pixelsSent        | 0           | 32          | 64          |
| pixelsRemaining   | 64          | 32          | 1           |
| thisChunk         | 32          | 32          | 1           |
| bytesThisChunk    | 64          | 64          | 2           |
| ptr               | +64         | +128        | +130        |
| pixelsSent        | 32          | 64          | 65          |

### Conclusão

Para a maioria dos projetos com MCUs modernos, um FIFO maior (ou modos de burst) seria uma melhoria prática de alto impacto — especialmente para interfaces gráficas que mandam grandes áreas de pixels. Enquanto o hardware atual limita a 64 bytes, o ganho já obtido com preenchimento eficiente do FIFO serve como orientação clara: projetar drivers que explorem o FIFO ao máximo traz enormes ganhos de desempenho.

