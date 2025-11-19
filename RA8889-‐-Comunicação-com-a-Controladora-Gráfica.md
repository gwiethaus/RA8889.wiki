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

## Controle da linha CS (Chip Select) em RA887x/RA8889

### Considerações de Timing em Arduino Core e ESP-IDF

Os controladores gráficos das famílias RA8875, RA8876, RA8877 e RA8889 utilizam um bloco SPI bastante sensível aos tempos de ativação e desativação do sinal CS (Chip Select). Embora esses tempos sejam extremamente curtos — tipicamente na ordem de 10 a 20 nanosegundos para tCSS (setup após CS ir para LOW) e tCSH (hold time antes de CS voltar para HIGH), e cerca de 30 a 50 nanosegundos para tDIS (deselect time) — o respeito a essas margens é obrigatório para garantir comunicação estável com o controlador. Observe na figura abaixo o timming do CS e a tabela que mostra os tempos para o RA8889.

(figura do CS na escrita)

<table>
  <tr>
    <th rowspan="2">Símbolo</th>
    <th rowspan="2">Parâmetro</th>
    <th colspan="2">Classificação (ns)</th>
  </tr>
  <tr>
    <th>Min.</th>
    <th>Max.</th>
  </tr>

  <tr>
    <td>t2</td>
    <td>Cycle time</td>
    <td>20</td>
    <td>10000</td>
  </tr>

  <tr>
    <td>t1</td>
    <td>CS setup time to rising edge of SCL</td>
    <td>1/(2*t2)</td>
    <td>--</td>
  </tr>

  <tr>
    <td>t3</td>
    <td>CS hold time from rising edge of SCL</td>
    <td>1/(2*t2)</td>
    <td>--</td>
  </tr>

  <tr>
    <td>t4</td>
    <td>Data setup time to rising edge of SCL</td>
    <td>5</td>
    <td>--</td>
  </tr>

  <tr>
    <td>t5</td>
    <td>Data hold time from rising edge of SCL</td>
    <td>5</td>
    <td>--</td>
  </tr>

  <tr>
    <td>t6</td>
    <td>Data output valid from falling edge of SCL</td>
    <td>5</td>
    <td>20</td>
  </tr>
</table><br>

O detalhe importante é que nem o Arduino Core nem o ESP-IDF garantem automaticamente esses tempos de setup/hold, com exceção de atrasos mínimos inerentes ao próprio hardware. Em outras palavras, ao controlar a linha CS manualmente, o desenvolvedor fica responsável por inserir um pequeno atraso entre alterar o nível do CS e iniciar ou finalizar uma transação SPI. No caso da família RA887x/RA8889, esse atraso pode ser extremamente curto, mas frequentemente maiores que um ciclo de clock do controlador, como foi vista na tabela acima.

No ESP32 a 240 MHz, um NOP corresponde a aproximadamente 4 ns. Assim, de cinco a dez instruções NOP costumam ser suficientes para ultrapassar os tempos exigidos pelo datasheet dos controladores RAiO, fornecendo margens de segurança robustas sem comprometer o desempenho. Esses delays são virtualmente imperceptíveis em termos de tempo absoluto, mas fazem diferença em controladores de vídeo, especialmente nos primeiros ciclos após a ativação do barramento.

Quando o controle de CS é realizado pelo hardware do ESP-IDF, a situação muda. Ao registrar um dispositivo via `spi_bus_add_device()`, o próprio driver de SPI é responsável por abaixar o CS imediatamente antes da transação e levantá-lo logo após sua conclusão. Não existe garantia explícita de delays internos para acomodar requisitos de setup/hold, porém o próprio encadeamento da transação, a preparação dos buffers DMA e o tempo até o primeiro pulso de clock *introduzem naturalmente atrasos* muito superiores aos requeridos pelo RA887x. Na prática, no modo automático o tempo entre o CS ir para LOW e o primeiro pulso de clock costuma superar facilmente dezenas ou centenas de nanossegundos. Para os controladores RAiO, isso é mais que suficiente para atender ao datasheet, tornando o modo de CS automático uma solução segura e eficiente — desde que cada transação SPI seja completa (ex.: comando+parâmetros enviados em um único envio).

Existe, porém, um caso no qual o **CS automático do ESP-IDF** não é suficiente: situações onde o protocolo exige manter o CS baixo durante múltiplas operações independentes, como sequências comando-depois-dados executadas em duas transmissões separadas. Nesse caso, o comportamento padrão do driver SPI levantaria o CS ao final de cada transmissão, o que violaria o protocolo do RA887x. A solução natural é ativar o flag `SPI_TRANS_CS_KEEP_ACTIVE`, fazendo com que o hardware mantenha o **CS em nível baixo** entre transações consecutivas. Já no Arduino Core, onde o controle de CS é normalmente manual (a menos que se use `SPI.beginTransaction()` com pinos hardware dedicados), o desenvolvedor geralmente assume integralmente o papel de manter o CS estável e inserir os delays mínimos necessários.

É importante notar que, mesmo em ambientes Arduino, o simples uso de `digitalWrite()` ou `gpio_set_level()` não garante os tempos de setup/hold por si só; o processador alterna o nível do pino e, em seguida, o código continua imediatamente. Assim, ao controlar CS manualmente, o driver deve inserir alguns ciclos de NOP entre baixar CS e iniciar a transferência, e novamente antes de levantá-lo. Ainda que esses tempos sejam minúsculos, respeitar essas margens evita problemas intermitentes de comunicação, especialmente em frequências SPI elevadas (20–50 MHz para RA887x, dependendo do modelo).

**Macro de inclusão de instrução assembly `nop`**

```c++
#if defined(__GNUC__)
  #define NOP() __asm__ __volatile__("nop")
#elif defined(__ICCAVR__)
  #define NOP() __no_operation()
#elif defined(_MSC_VER)
  #define NOP() __nop()
#else
  #define NOP() do {} while(0)
#endif
```

**Função de Baixar e Levantar CS**

```c++
void Bus_SPI::SetCS(uint8_t level_cs)
{
  if (_lock_bus) return;
#if defined(SPI_ARDUINO_CORE)
  level_cs == 0 ? digitalWrite(_cfg.pin_cs, LOW) : /*SS_RESET */  digitalWrite(_cfg.pin_cs, HIGH); /*SS_SET*/
  
#elif defined(SPI_ESP32_NATIVE)
  if (level_cs == 1) {NOP(); NOP(); NOP(); NOP(); NOP();}           //Requer de 10 a 500 ns de tempo antes de subir CS para termino dos dados no barramento SPI
  gpio_set_level((gpio_num_t)_cfg.pin_cs, level_cs ? 1 : 0);
  if (level_cs == 0) {NOP(); NOP(); NOP(); NOP(); NOP();}           //Requer de 10 a 500 ns de tempo apos de baixar CS para termino dos dados no barramento SPI

#endif
}
```

Portanto, para garantir robustez e compatibilidade total, o driver deve oferecer ambos os modos de operação:

- Modo CS automático, utilizado quando o ESP-IDF controla o CS por hardware, ideal para transações únicas e completas, sem necessidade de intervenções manuais.
- Modo CS manual, indispensável em contextos Arduino Core ou quando a aplicação exige sequências específicas de comandos e dados sem interrupção do CS, e que inclui pequenos delays via NOP para cumprir os tempos mínimos exigidos pelo datasheet do RA887x/RA8889.

Essa abordagem híbrida permite que a camada de abstração do driver funcione corretamente tanto em ambientes Arduino quanto no ESP-IDF, garantindo maior portabilidade, segurança elétrica e conformidade com os requisitos temporais dos controladores RAiO. Com ela, o desenvolvedor tem controle total sobre o fluxo de dados, podendo ajustar o comportamento conforme a necessidade de cada aplicação, sem abrir mão da estabilidade durante comunicações SPI de alta velocidade com controladoras gráficas complexas.

