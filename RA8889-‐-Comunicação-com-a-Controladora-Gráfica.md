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

# Controle da Linha CS (Chip Select)

## Requisitos de Timing Relativos ao Ciclo de Clock SPI

Os controladores gráficos das famílias RA8875, RA8876, RA8877 e RA8889 utilizam uma interface SPI cujos requisitos de temporização são definidos em função do ciclo de clock SPI ($t_2$). O **$t_2$**, que representa o tempo de um ciclo de clock, pode variar de **20 ns (50 MHz)** até **10.000 ns (100 kHz)**, dependendo da frequência de operação do SPI.

O datasheet não especifica tempos absolutos fixos para a ativação e desativação do CS, mas sim tempos relativos a **$t_2$**. Esses tempos são essenciais para garantir que o controlador RAiO identifique corretamente o início e o fim de cada transação SPI. Os parâmetros críticos são:

- **$t_1$ — CS setup time** (tempo de estabilização do CS antes da borda de subida do SCL): Deve ser $\ge \frac{1}{2} \cdot t_2$. Isso significa que, após o CS ser colocado em nível LOW, é obrigatório aguardar pelo menos metade do período do clock antes do primeiro pulso ativo de SCL.

- **$t_3$ — CS hold time** (tempo de retenção do CS após a borda de subida do SCL): Também definido como $\ge \frac{1}{2} \cdot t_2$. Representa o tempo mínimo que o CS deve permanecer em nível LOW após o último pulso válido do clock SPI.

Em frequências comuns de operação (por exemplo, 20–40 MHz), o valor de $\frac{1}{2} \cdot t_2$ fica entre 10 e 25 ns. Esse intervalo, embora pequeno, é obrigatório: o RA887x/RA8889 exige que a linha CS esteja estável por esse tempo antes e depois de uma transação para evitar a corrupção de dados ou comandos.

<p align="center">
  <img width="537" height="602" src="https://github.com/user-attachments/assets/f167203d-eb50-472a-9e59-b61d315c2527"">
  <br>
  <em><b>Figura</b> – Timming e Forma de onda de Interface SPI pelo barramento **SPI 4-wire** do RA8889</em>
</p><br>

**Tabela** - 4-wire SPI I/F Timing<br>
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

### Outros Parâmetros de Timing e Ausência de Deselect Time

A tabela de timing do datasheet complementa as restrições de CS com requisitos de estabilidade dos dados em relação ao clock:

- **$t_4$ — Data setup time**: Tempo mínimo ($\ge 5 \text{ ns}$) para o dado se estabilizar antes da borda de subida do SCL.
- **$t_5$ — Data hold time**: Tempo mínimo ($\ge 5 \text{ ns}$) para o dado permanecer estável após a borda de subida do SCL.
- **$t_6$ — Data output valid**: Define o tempo (entre $5 \text{ ns}$ e $20 \text{ ns}$) em que a saída de dados é válida após a borda de descida do SCL durante operações de leitura.

Diferentemente de alguns controladores, o RA887x/RA8889 não define um tempo explícito para o CS permanecer HIGH após a transação (conhecido como deselect time). A restrição prática é cumprida pelo $t_3$, que já determina o tempo mínimo de retenção do CS após o último pulso de clock. A latência natural (processing gap) entre operações subsequentes é mais do que suficiente para atender a qualquer exigência implícita.

### Estratégias de Controle de CS em ESP-IDF e Arduino Core

O respeito aos tempos $t_1$ e $t_3$ depende do modo de controle da linha CS: **automático** (via hardware) ou manual (via firmware).

**1. Controle Automático de CS no ESP-IDF**<br>

Quando um dispositivo SPI é registrado no ESP-IDF através de `spi_bus_add_device()`, o **hardware do ESP32** assume o controle de CS. O pipeline interno do periférico SPI (preparação de buffers, DMA e registradores) cria uma latência natural entre a ativação do CS (passando para LOW) e a geração do primeiro pulso de clock.

Essa latência estrutural (tipicamente dezenas de nanossegundos) é naturalmente maior que o requisito de $\frac{1}{2} \cdot t_2$, mesmo em altas frequências. Dessa forma, o modo de controle automático no ESP-IDF satisfaz integralmente os tempos $t_1$ e $t_3$ sem a necessidade de intervenções adicionais do firmware. Essa é uma solução segura e eficiente para transações únicas e completas (por exemplo, envio de comando e parâmetros em um único buffer).

**Exceção**: Se o protocolo exigir que o CS permaneça **LOW** durante múltiplas transmissões separadas (comum no RA887x/RA8889), o controle automático padrão falhará, pois ele levanta o CS entre chamadas a `spi_device_transmit()`. A solução é usar o flag `SPI_TRANS_CS_KEEP_ACTIVE` para instruir o hardware a manter o CS ativo.

**2. Controle Manual de CS (Arduino Core e Implementações Customizadas)**<br>

No ambiente Arduino Core e em qualquer controle manual (onde o firmware define o nível lógico do pino CS), o desenvolvedor se torna responsável por garantir os tempos $t_1$ e $t_3$. Uma vez que funções como `digitalWrite()` ou `gpio_set_level()` alteram o nível lógico rapidamente (em um único ciclo), é crucial inserir um pequeno atraso:

- Após baixar o CS e antes de iniciar a comunicação (para $t_1$).
- Após o final da transferência e antes de levantar o CS (para $t_3$).

No ESP32 operando a 240 MHz, uma instrução **NOP (No Operation)** leva cerca de 4 ns. A inserção de um conjunto de cinco a dez instruções NOP (macros de inclusão de assembly são ideais para isso) é suficiente para ultrapassar com segurança o requisito de $\frac{1}{2} \cdot t_2$ nas maiores velocidades permitidas. Esses atrasos, sendo virtualmente imperceptíveis em tempo absoluto, garantem a estabilidade da comunicação e eliminam o risco de comandos ignorados.

**Exemplo de Implementação com NOPs**

O código a seguir demonstra como a inclusão de NOPs é utilizada para inserir os atrasos necessários para cumprir $t_1$ e $t_3$ no controle manual:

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

No `SetCS()`, o delay com `NOPs`  é estrategicamente inserido após o comando para baixar o CS (level_cs == 0) para garantir $t_1$ e antes do comando para levantar o CS (level_cs == 1) para garantir $t_3$.

**Abordagem Híbrida: Otimizando Estabilidade e Portabilidade**

A **abordagem híbrida** é fundamental para garantir a estabilidade e a portabilidade do driver em diferentes plataformas. Ela combina o uso do modo automático do ESP-IDF, que oferece latência natural através do hardware, com o modo manual, que exige delays (`NOPs`) em ambientes como o Arduino Core. Ao respeitar os tempos $t_1$ e $t_3$ definidos pelo datasheet, a comunicação com a família RA887x/RA8889 se torna confiável em qualquer frequência suportada.

- O **Modo CS Automático** no ESP-IDF é o preferencial para transações completas, pois aproveita a latência natural do hardware para cumprir automaticamente os requisitos de $t_1$ e $t_3$.
- O **Modo CS Manual** é necessário no Arduino Core ou em sequências específicas de comando e dados que exigem que o CS permaneça contínuo (ativo). Nesse modo, o driver deve incluir pequenos delays (`NOPs`) para garantir a conformidade com o diagrama temporal do RA887x/RA8889.

Essa flexibilidade permite que a camada de abstração do driver funcione corretamente tanto em ambientes Arduino quanto no ESP-IDF. Ela confere ao desenvolvedor controle total sobre o fluxo de dados e a capacidade de ajustar o comportamento conforme a necessidade da aplicação, sem comprometer a estabilidade durante comunicações SPI de alta velocidade com os controladores gráficos RAiO.

# Conclusão

Entender o esquema de prefixo + CS é essencial para comunicação correta e eficiente com as controladoras RA887x/RA8889. A diferenciação clara entre comando e dado garante que a controladora interprete corretamente cada etapa da configuração e da escrita gráfica, enquanto o uso de LockBus/UnlockBus evita overhead e maximiza o desempenho em operações de alto volume, como atualizações de framebuffer.
