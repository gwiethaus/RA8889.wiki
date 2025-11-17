# Inicialização


## Teste do Display

Após ter dado os passos iniciais do barramento de comunicação entra a MCU e o controlador de display e as configurações iniciais do display (`Begin()`) pode se realizar teste se ele está operando corretamente ativando as barras de cores de teste. Ativar ou desativar o teste da barra de cores. Quando ativado, o RA8889 exibe um padrão de barras horizontais de várias cores na tela do display. Observe que essas barras são geradas em tempo real e não são gravadas através da memória de vídeo. Elas vem diretamente dos registros internos do RA8889.

```cpp
  gfx.DisplayTestBar(true);
```

# API


## Pixel

### WritePixels()






## Shape


## Text

