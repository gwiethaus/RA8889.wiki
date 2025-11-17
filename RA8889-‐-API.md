# Inicialização


## Teste do Display

Após ter dado os passos iniciais do barramento de comunicação entra a MCU e o controlador de display e as configurações iniciais do display (`Begin()`) pode se realizar teste se ele está operando corretamente ativando as barras de cores de teste. Ativar ou desativar o teste da barra de cores. Quando ativado, o RA8889 exibe um padrão de barras horizontais de várias cores na tela do display. Observe que essas barras são geradas em tempo real e não são gravadas através da memória de vídeo. Elas vem diretamente dos registros internos do RA8889.

```cpp
  gfx.DisplayTestBar(true);
```

# API


## Pixel

### WritePixels()

```c++
void RA8889::WritePixels(const void* color_buffer,
                               uint32_t num_pixels,
                               bool auto_increment   // true = avança cursor, false = mantém posição (cursosr interno do display)
                              ) 
{
#if defined(SPI_ARDUINO_CORE)
  if(!auto_increment) GotoPixel_XY(0, 0);                      // Posição inicial

  // Determina quantos pixels cabem em um FIFO do RA8889
  uint8_t bytesPerPixel = _bpp/8;                              //bytes por pxiel baseado no bits per pixel (8/16/24)
  uint8_t size_pixel = bytesPerPixel == 3 ? 4 : bytesPerPixel; //Se for 24 bpp (3 bytes/pixel), precisa arredondar para 4 para manter alinhamento SPI/DMA.

  uint32_t pixelsPerChunk = RA8889_FIFO_SIZE / size_pixel;     //numero de pixels que cabem no FIFO
  uint32_t bytesPerChunk = pixelsPerChunk * bytesPerPixel;    //quantos bytes por chunck ira ocupar

  uint32_t pixelsSent = 0;
  const uint8_t* ptr = static_cast<const uint8_t*>(color_buffer); 

  uint32_t pixelsRemaining = 0;
  uint32_t thisChunk = 0;
  uint32_t bytesThisChunk = 0;
  uint16_t i = 1;

  _bus->CmdWrite(REG_MRWDP);                                   // Memory Data Read/Write Port

  while (pixelsSent < num_pixels) {
    // Calcula quantos pixels ainda restam
    pixelsRemaining = num_pixels - pixelsSent;                 //pixel restantes depois que enviou algo
    thisChunk = (pixelsRemaining < pixelsPerChunk) ? pixelsRemaining : pixelsPerChunk;
    bytesThisChunk = thisChunk * bytesPerPixel;
    
    // Envia bloco de pixels via SPI (rápido)
    _bus->LockBus();
    _bus->WriteBytes(ptr, bytesThisChunk);
    _bus->UnlockBus();
    ptr += bytesThisChunk;
    pixelsSent += thisChunk;

   }

#elif defined(SPI_ESP32_NATIVE)
  if(!auto_increment) GotoPixel_XY(0, 0);                      //Posição inicial
  uint32_t len = num_pixels * (_bpp/8);                        //Tamanho do framebuffer
  const uint8_t* ptr = static_cast<const uint8_t*>(color_buffer); 
  _bus->CmdWrite(REG_MRWDP);                                   // Memory Data Read/Write Port
  _bus->LockBus();                                             //Baixa CS
  _bus->WriteBytes(ptr, len);                                  //Envia bloco de pixels via SPI (rápido)
  _bus->UnlockBus();                                           //Sobe CS
  
#endif
}
```




## Shape


## Text

