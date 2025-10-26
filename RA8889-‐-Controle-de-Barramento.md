# Visão Geral

Através de uso de interface OOP podemos escolher facilmente o tipo de barramento de comunicação e configurar ele. Inicia-se este implementação que terá que sofrer mudança em todos os métodos onde se escreve ou lê o barramento SPI que agora será via interface IBus. O usuário poderá escolher entre Bus I2C, SPI e Parallel 8080 para comunicação do o display. Segue um exemplo modelo abaixo que já está pronto a estrutura básica para ajustar os métodos e classes.

# Classe Bus_SPI

É possível fazer o controle quando se deseja que o barramento SPI opere em modo de transferencia de volume de dados ou que fique sempre ativo durante o tempo de vida da aplicação. Para este controle de utilzia de duas variaveis itenrnas _spi_begintransaction que indica quando a execucao de um beginTransaction() foi executado e esta ativo e _spi_startwrite quando indica que um bloco de escrita foi ativo através do uso da função StartWrite()/EndWrite().

Quando utilzia um comando de escrita ou leitura o barramento fica bloqueado moemtnaneamente para a transferencia através do pino CS (Chip Select). O pino CS escolhido é o que seleciona o dispostivio para ser usado quando estiver em LOW e liberado apra outro quandoe stiver em HIGH. A transação indica quando o barramento está sendo endereçado para o CS ativo (LOW) para um determinado dispositivo.

Esta função quando em utilziação marca com `_spi_startwrite = true`, indicando que a transação precisa ser finalizada com == EndWrite() == e qualqeur outra função que se utilziae de transação irá verificar internamente com ChechTransation() se a transação esta ativa e se iniciou _spi_startwrite  = true. 

```cpp
bool Bus_SPI::StartWrite(void)
{
  if (!_spi_init) return false;
  if (!_spi_transaction) {
    spi->beginTransaction(SPISettings(_spi_clockmax, _spi_dataorder, _spi_datamode));
    _spi_transaction = true;
	_spi_startwrite = true;
    return true;
  }
  return false;
}
```

A função EndWrite() indica quando uma transação esta ativa e finalzia ela, e desta forma _spi_transaction = false, finalziando o bloco de transferencia em volume (Bulk) via SPI.

```cpp
void Bus_SPI::EndWrite(void)
{
  if (!_spi_init) return;
  if (!_spi_startwrite) return;
  if (_spi_transaction) spi->endTransaction();
  _spi_transaction = false;
  _spi_startwrite = false;
}
```

como finaçlizou a transferencia em bulk e a transação não estão mais ativas, é de se esperar que causaria erro ao inciiar uma escrita de dados via SPI, ja que nao possui mais uma transação. APra isso dentro das funç~eso de leitura e escrita via SPI, existe uma função chamada checkTransaction que irá garantir novamente que as transação fique ativa novamente até o fim do ciclo de vida da aplicação. Por exemlo a funcao de escrita de dados pela SPI.

```cpp
void Bus_SPI::CmdWrite(uint8_t cmd)
{
  CheckTransaction();
  SetCS(0);                                    //SS_RESET
  RwByte(SPI_CMDWRITE);                        //0x00, Avisa Display que será um comando
  RwByte(cmd);                                 //Envia um comando de 1 byte para o Display
  SetCS(1);                                    //SS_SET
}
```

## Uso da classe IBus

```cpp
Bus_SPI spi;
RA8889 gfx(PIN_CS, PIN_RESET);

void setup() {
     
  IBus::SPIBusConfig_t cfg;
  cfg.spi_type = FSPI_HOST;                 //Usando barramento FSPI
  cfg.pin_mosi = 23;                        //Pino MOSI - Master-Out, Slave-In
  cfg.pin_miso = 19;                        //Pino MISO - Master-In, Slave-Out
  cfg.pin_sclk = 18;                        //Pino Clock
  cfg.pin_cs   = 5;                         //Pino Chip Select
  cfg.freq_write = 40000000;                //Frequencia de escrita de 40MHz
  
  spi.Config(&cfg);                         //Grava a configuração
  gfx.setBus(spi);                          //Seta o Bus SPI
  gfx.Begin();                              //inicializa o display 
  gfx.setBacklignt(BL_PIN);                 //Seta pino do controle de backlight
  gfx.Backlight(true);                      //aciona o backlight
  gfx.DisplayOn(true);                      //liga o dsiplay exibindo conteudo da memória
  
}
```

Permitindo escolher o bus de uso do display, como SPI, I2C ou Parallel 8080 bastando apenas fazer como no código a seguir.

```cpp
Bus_I2C i2c;
RA8889 gfx(PIN_CS, PIN_RESET);

void setup() {
     
  IBus::I2CBusConfig_t cfg;
  cfg.pin_sda = 20;                         //Pino SDA
  cfg.pin_scl = 21;                         //Pino SCL
  cfg.addr    = 0x08                        //Endereço inicial do dispositivo slave
  cfg.pin_cs   = 5;                         //Pino Chip Select
  cfg.freq_write = 30000000;                //Frequencia de escrita de 30MHz
  
  spi.Config(&cfg);                         //Grava a configuração
  gfx.setBus(i2c);                          //Seta o Bus I2C
  gfx.Begin();                              //inicializa o display 
  gfx.setBacklignt(BL_PIN);                 //Seta pino do controle de backlight
  gfx.Backlight(true);                      //aciona o backlight
  gfx.DisplayOn(true);                      //liga o dsiplay exibindo conteudo da memória
  
}
```


