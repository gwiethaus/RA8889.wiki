## 🛠️ Reset Completo do RA8889

O RA8889 possui um comando de reset que pode ser enviado via interface de controle (SPI, I²C ou paralela). Esse comando reinicia o chip e irá limpar os registradores internos. No entanto, não existe nessa microcontroladora um a limpeza na memória interna, isso porque se existe uma limpeza, significa inserir zeros na memória e o valor zero é a cor preta. Em alguns casos, mesmo o reset e ou simplesmente ligar o display a última imagem será exibida na tela e desta forma a limpeza é nada mais que escrever pixel de cor para a memória de vídeo, após ter inicializado a controladora de display.

## 🛠️ Limpando a Memória de Vídeo

O RA8889 possui um buffer de quadro interno de 128 Mb SDRAM. Para limpar a memória de vídeo, você pode escrever um valor específico em toda a área do buffer. Por exemplo, escrever 0x00 (preto) ou 0xFF (branco) em todas as posições da memória.

Passos sugeridos:

1. Iniciar a escrita no início da memória de vídeo: Utilize o comando apropriado para acessar o início do buffer de memória.
2. Escrever um valor específico em toda a memória: Envie o valor desejado (por exemplo, 0x00 ou 0xFF) para cada posição de memória.
3. Confirmar a escrita: Verifique se todos os dados foram escritos corretamente, lendo de volta a memória e comparando com o valor esperado.

Esse processo pode ser repetido sempre que o dispositivo for ligado para garantir que a memória de vídeo esteja limpa.
