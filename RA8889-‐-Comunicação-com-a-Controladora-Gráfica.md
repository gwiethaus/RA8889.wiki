# Comunicação SPI com a Controladoras Gráfica

Quando utilizamos a interface SPI para comunicação com controladoras gráficas da família RA887x / RA8889, é importante compreender que cada transferência precisa indicar explicitamente se o que será enviado é um **comando** ou um **dado**. Isso ocorre porque o barramento SPI é serial e genérico, e, ao contrário de interfaces paralelas (que possuem o pino RS/DI para distinguir comando de dado), o SPI não possui pino/linha dedicada para diferenciar comando e dado. Portanto, a seleção entre **comando** e **dado** é feita enviando previamente um **byte de controle** (ou **byte de prefixo**), que funciona como um marcador. Esse marcador informa à controladora como interpretar o próximo byte (ou sequência de bytes).

Além disso, é o sinal **CS (Chip Select)** é responsável por delimitar o início e o fim de uma transação SPI.

- Quando CS vai para nível lógico baixo, a controladora entende que uma nova operação será iniciada.
- Quando CS volta ao nível alto, a operação é finalizada.

(Colocar uma figura como funciona o timming)

## Mapeamento de Marcadores de Controle (SPI Prefix Byte)

|Família                   | Prefixo (Comando)    | Prefixo (Dado Write) | Prefixo (Dado Read)  | Prefixo (Status Read)|
|:------------------------:|:--------------------:|:---------------------|:---------------------|:---------------------|
|RA8875                    | 0x80                 | 0x00                 | 0x40                 | 0xC0                 |
|RA8876 / RA8877 / RA8889  | 0x00                 | 0x80                 | 0xC0                 | 0x40                 |

> Observe que o RA8875 utiliza um esquema de prefixos distinto do RA8876/77/8889.
> Por isso bibliotecas não são 100% compatíveis entre essas famílias.

### Prefixos

**RA8876 / RA8877 / RA8889***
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

### Exemplo de escrita de comando simples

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
- Configurar modo gráfico
- Ajustar ponteiros internos
- Configurar registradores de cor/forma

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

### Por que LockBus / UnlockBus existe?

Quando enviamos **muitos dados consecutivos**, como:

- Preenchimento de tela
- Transferência de imagem
- Atualização de framebuffer
- Desenho de formas complexas

Se fizermos CS subir e descer a cada byte ou palavra, isso causa:

- sobrecarga (overhead) na transmissão
- redução drástica na velocidade real do SPI
- quebra da lógica interna de auto-incremento do RA88xx

Para evitar isso, usa-se uma estrutura de bloqueio de bus ou Lock Bus:

```c++
_bus->LockBus();         // CS permanece baixo
_bus->WriteBytes(ptr, bytesThisChunk);   // DMA ou burst SPI
_bus->UnlockBus();       // CS volta ao alto no final
```

Assim, a controladora interpreta todo o bloco como:

> "Isto é tudo do mesmo tipo (dados), continue armazenando no endereço que já te informei".

| Conceito             | Função                                             |
|:---------------------|:---------------------------------------------------|
| CS (Chip Select)     | Define o início e fim da transação SPI             |
| Prefixo SPI          | Indica à controladora se é comando ou dado         |
| CmdWrite/DataWrite   | Usado para operações curtas                        |
| WriteBytes           | Usado para operações em massa                      |
| LockBus/UnlockBus    | Mantém CS baixo, otimiza transmissões longas (DMA) |







