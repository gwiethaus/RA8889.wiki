# Bytes/Bits Dummy

Nos controladores RA8876 / RA8877 / RA8889, não possui o uso de dummy bits/bytes quando realiza comunicação entre a MCU e a Controladora. E isso não é por acaso: esses controladores foram projetados para serem write-only e leitura direta sem pipeline interno que exija “tempo extra” para processamento de comandos e dados. Diferentemente como ocorre em controladoras de displays como ILI9341 / ILI9488 / ILI9486 / ST7789 que podem exigir dummy de 8 bits ou de 2 bits ((modos 18 bits, 16 bits etc) de leituras. Apesar do display baseado em RA887x/RA8889 não requerer estes bits/bytes, é importante logo a seguir entender o que vem a ser isso com mais detalhes.

## O que é o “dummy byte” (ou dummy bits) na SPI?

O dummy é um período de clock onde o mestre SPI continua gerando pulsos, mas sem transmitir dados úteis, mantendo seu nível lógico baixo, ou seja:

1. O mestre manda clocks
2. os bits enviados são ignorados
3. o escravo só começa a responder depois desse atraso.

É considerado, desta forma, um “tempo vazio” para dar tempo ao dispositivo processar um comando ou preparar dados de leitura.

Para displays que utilizam estes bits dummy podem gerar várias consequências é os dados a ser retornados, cujos os bits vem deslocados, resultando em bytes incorretos. Quando se desabilita ou não utiliza estes bits dummy em que a controladora exige, alguns problemas típicos podem ser encontrados como:

- Leitura de pixel volta 0xFF 0xFF ou valores aleatórios
- Leitura de ID do display retorna 0x00 ou 0xFF
- Algumas funções de verificação de estado podem falhar
- Pode falhar leitura do “TEAR EFFECT” (linha de sincronismo)

## Por que isso existe?

Muitos chips SPI — principalmente memórias flash, sensores e displays com controladores complexos — exigem um pequeno tempo entre enviar um comando e assim o dispositivo começar a responder. Esse tempo é usado internamente pelo chip para:

- Preparar buffers
- Fazer prefetch de memória
- Posicionar ponteiros
- Preparar dados para leitura
- Sincronizar pipelines internos

Desta forma, o DUMMY serve para gerar atrasos na controladora sem a necessidade de atrasos controlados por software.

Na interface SPI entre o ESP32 e a controladora de display que **não usam bits/byte dummy**, pode-se verificar que a configuração SPI possui um flag `SPI_DEVICE_NO_DUMMY`, como mostra no exemplo abaixo.

```c++
  spi_device_interface_config_t devcfg = {
      .command_bits = 0,
      .address_bits = 0,
      .dummy_bits = 0,
      .mode = 0, //SPI mode 0
      .duty_cycle_pos = 0,
      .cs_ena_pretrans = 0,
      .cs_ena_posttrans = 0,
      .clock_speed_hz = s.tft_spi_freq * 100000,
      .input_delay_ns = 0,
      .spics_io_num = (gpio_num_t)s.pin_tft_cs,
      .flags = SPI_DEVICE_NO_DUMMY,
      .queue_size = 6,
      .pre_cb = lcd_spi_pre_transfer_callback,
      .post_cb = lcd_spi_post_transfer_callback};
  ...
  ...
  ESP_ERROR_CHECK(spi_bus_add_device((_cfg.spi_host == VSPI) ? VSPI_HOST : HSPI_HOST, &devcfg, &_spi_handle));
```

Para o caso de utilizar bits/bytes dummy, não existe flag para isso, no entanto, é possível realizar a cada envio de comando ou dados o envio de determinados números de bits dummy, bastando configurar o parâmetro de transação '.dummy_bits', como no exemplo abaixo.

```c++
...
spi_transaction_t t = {};
t.length = 8 * data_len;
t.dummy_bits = 8;   // ← ativa 1 byte dummy
...
```

**Resumo:**<br>
🟢 Sem flag o bit/bytes dummy permitido, configura parâmetro '.dummy_bits' na transação<br>
🔴 Com flag `SPI_DEVICE_NO_DUMMY`, dummy nunca é usado<br>

# Comunicação SPI com a Controladoras Gráfica

Quando utilizamos a interface SPI para comunicação com controladoras gráficas da família RA887x / RA8889, é importante compreender que cada transferência precisa indicar explicitamente se o que será enviado é um **comando** ou um **dado**. Isso ocorre porque o barramento SPI é serial e genérico, e, ao contrário de interfaces paralelas (que possuem o pino RS/DI para distinguir comando de dado), o SPI não possui pino/linha dedicada para diferenciar comando e dado. Portanto, a seleção entre **comando** e **dado** é feita enviando previamente um **byte de controle** (ou **byte de prefixo**), que funciona como um marcador. Esse marcador informa à controladora como interpretar o próximo byte (ou sequência de bytes).

Além disso, é o sinal **CS (Chip Select)** é responsável por delimitar o início e o fim de uma transação SPI.

- Quando CS vai para nível lógico baixo, a controladora entende que uma nova operação será iniciada.
- Quando CS volta ao nível alto, a operação é finalizada.

<p align="center">
  <img width="632" height="398" src="https://github.com/user-attachments/assets/d3a1b60a-faeb-421b-90c0-7b15171b8ec8"">
  <br>
  <em><b>Figura</b> – Timming de leitura do registrador de Status pelo barramento **SPI 3 wire** do RA8889</em>
</p>

Observe na figura acima, os dois bits [7-6] de prefixo A0 e WR# é o valor de (``#define SPI_STATUSREAD 0x40``) é o que realmente importa e será considerado pela controladora. Após isso o próximo byte que o RA8889 envia ao MCU é o estado do **registrador STRS**. Perceba que entre o byte de prefixo e os dados enviados pela RA8889 estão entre as linhas **XnSCS** que representa o **CS (Chip Select)** indicando o inicio e fim da estrutura de transmissão. Este mesmo modelo de estrutura ocorre tanto para a leitura como para escrita da controladora gráfica.

## Mapeamento de Marcadores de Controle (SPI Prefix Byte)

|Família                   | Prefixo (Comando)    | Prefixo (Dado Write) | Prefixo (Dado Read)  | Prefixo (Status Read)|
|:------------------------:|:--------------------:|:---------------------|:---------------------|:---------------------|
|RA8875                    | 0x80                 | 0x00                 | 0x40                 | 0xC0                 |
|RA8876 / RA8877 / RA8889  | 0x00                 | 0x80                 | 0xC0                 | 0x40                 |

> Observe que o RA8875 utiliza um esquema de prefixos distinto do RA8876/77/8889.
> As bibliotecas não são 100% compatíveis entre essas famílias.

### Prefixos

**RA8876 / RA8877 / RA8889**
```c++
#define SPI_CMDWRITE     0x00  // Escrever Comando
#define SPI_DATAWRITE    0x80  // Escrever Dado
#define SPI_DATAREAD     0xC0  // Ler Dado
#define SPI_STATUSREAD   0x40  // Ler Status
```

**RA8875**
```c++
#define SPI_CMDWRITE     0x80  // Escrever Comando
#define SPI_DATAWRITE    0x00  // Escrever Dado
#define SPI_DATAREAD     0x40  // Ler Dado
#define SPI_STATUSREAD   0xC0  // Ler Status
```

### Exemplo de Envio de Comando Único

```cpp
void Bus_SPI::CmdWrite(uint8_t cmd)
{
  CheckTransaction();
  SetCS(0);                       // Inicia a transação
  RwByte(SPI_CMDWRITE);           // Envia o prefixo dizendo "o próximo byte é comando"
  RwByte(cmd);                    // Envia o comando propriamente dito
  SetCS(1);                       // Finaliza a transação
}
```

Quando enviar um único comando/dado por vez funciona bem quando realiza operações curtas como:
- Configuração de registradores internos
- Seleção de modo gráfico
- Ajustar ponteiro interno de memória
- Configurar registradores de cor/forma
- Controle de IRQ, PWM etc.

Nessas situações a sequência abaixo se torna suficiente para operações simples:

```bash
CS baixo → prefixo → comando/dado → CS alto
```

## Estrutura da Transação SPI

| Evento           | Ação                                                                       |
|:-----------------|:---------------------------------------------------------------------------|
| **CS = LOW**     | Inicia a transação SPI                                                     |
| **Prefixo SPI**  | Informa se o próximo byte é **comando**, **dado**, ou se será **leitura**  |
| **Payload**      | Comando ou dados em si (1 ou mais bytes)                                   |
| **CS = HIGH**    | Finaliza a transação                                                       |

### Exemplo de Transferências Longas (DMA, Imagens, Buffers)

Ao enviar grandes blocos de dados, não é eficiente alternar CS a cada byte. 

Quando enviamos **muitos dados consecutivos**, como:

- Preenchimento de tela
- Transferência de imagem
- Atualização de framebuffer
- Desenho de formas complexas

Se fizermos CS subir e descer a cada byte ou palavra, isso causa:

- sobrecarga (overhead) na comunicação
- quebra da lógica interna de auto-incremento de endereço do RA88xx
- redução drástica na velocidade real do SPI

Para evitar isso, usa-se uma estrutura de bloqueio de bus ou Lock Bus:

```c++
_bus->LockBus();         // CS permanece baixo
_bus->WriteBytes(ptr, bytesThisChunk);   // DMA ou burst SPI
_bus->UnlockBus();       // CS volta ao alto no final
```

Assim, a controladora interpreta todo o bloco como:

> "Todos esses bloco são dados sequenciais de mesmo tipo, continue armazenando no endereço que já te informei".

| Conceito             | Função                                             |
|:---------------------|:---------------------------------------------------|
| CS (Chip Select)     | Define o início e fim da transação SPI             |
| Prefixo SPI          | Indica à controladora se é comando ou dado         |
| CmdWrite/DataWrite   | Usado para operações curtas                        |
| WriteBytes           | Usado para operações em massa                      |
| LockBus/UnlockBus    | Mantém CS baixo, otimiza transmissões longas (DMA) |

## Conclusão

Entender o esquema de prefixo + CS é essencial para comunicação correta e eficiente com as controladoras RA887x/RA8889. A diferenciação clara entre comando e dado garante que a controladora interprete corretamente cada etapa da configuração e da escrita gráfica, enquanto o uso de LockBus/UnlockBus evita overhead e maximiza o desempenho em operações de alto volume, como atualizações de framebuffer.
