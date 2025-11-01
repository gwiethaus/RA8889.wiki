# Escrita Leitura de Registradores

Para acessar um registrador de configuração, o usuário deve realizar uma única operação de "Escrita de Endereço" para configurar o endereço do registrador. Em seguida, realize uma operação de "Leitura/Escrita de Dados" para especificar os dados a serem armazenados ou lidos nos registradores ou da memória especificados no ciclo de "Escrita de Endereço". As Leituras/escritas de dados subsequentes, sem uma "Escrita de Endereço" para alterar o endereço do registrador, não irá incrementar automaticamente o endereço do registrador, mas o endereço da memória interna será automaticamente incrementado se o acesso aos dados da memória for feito através da Porta de Dados da Memória (REG[04h]).

Para escrever dados de exibição em uma Abertura de Janela, especifique as coordenadas da janela, seguidas por escritas de dados em rajada na Porta de Dados da Memória para preencher a janela. Nessa sequência, o endereço da memória interna é incrementado automaticamente.

## Procedimento de Escrita em Registrador

1. Realize uma escrita de endereço para configurar os bits [7-0] de endereço do registrador.
2. Realize uma escrita de dados para atualizar o conteúdo do registrador.

## Procedimento de Leitura em Registrador
1. Realize uma escrita de endereço para configurar os bits[7-0] de endereço do registrador.
2. Realize uma leitura de dados para obter o valor do registrador.

## Procedimento de Escrita na Memória

O RA8889 fornece um procedimento especial para minimizar o fluxo de configuração para acesso a dados de imagem.

1. Defina os registradores da janela ativa antes de escrever quaisquer dados de imagem.
2. Configure a posição de escrita de uma imagem a partir do registrador REG[5Fh] até REG[62h].
3. Realize uma escrita de endereço para apontar para o Registrador da Porta de Dados da Memória (REG[04h]).
4. Realize escritas de dados para preencher a janela em posições que desejar. Cada escrita na Porta de Dados da Memória incrementará automaticamente o endereço de memória interno.

>>Nota: PAra entender como funciona a fila FIFO de escrita de memória, sugiro ler sobre o assunto em xxxxxxxxxxx
