## ⚙️ 3. Integração com LVGL (flush_cb)

Dentro do callback `flush_cb` (onde há tráfego volumoso), ficará algo assim:

```cpp
void my_disp_flush(lv_display_t *display, const lv_area_t *area, uint8_t *px_map)
{
  uint16_t *buf16 = (uint16_t *)px_map;
  uint32_t w = (area->x2 - area->x1 + 1);
  uint32_t h = (area->y2 - area->y1 + 1);
  uint32_t num_pixels = w * h;

  gfx.StartWrite();                                 // controla beginTransaction

  gfx.setWindow(area->x1, area->y1, w, h);

  gfx.WritePixels(px_map, w * h, true);            // envia pixels

  // Se este for o último flush da janela, reposiciona o cursor interno
  if (lv_disp_flush_is_last(display)) gfx.SetPixelPos(0,0);

  gfx.EndWrite();                                   // finaliza transação SPI

  lv_disp_flush_ready(display);
}
```

