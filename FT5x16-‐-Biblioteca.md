
## Classse FT 

## Constantes de Controle


## Variáveis Internas


## Funções Importantes

temos implementadas funções importantes de:

**1.** Transformação de coordenadas (ApplyTransform())

* Considera escala (scaleX e scaleY) e montagem invertida (_inverted_mount).

**2.** Leitura e consumo de eventos individuais (SampleTouch)

* Retorna coordenadas ajustadas para escala/inversão.
* Marca evento como consumido (TOUCH_UP).
* Atualiza _newtouch de acordo com o restante dos eventos ativos.

**3.** Controle de multitouch (AllowMultitouch(), IsAllowMultitouch(), setNumTouches(), getNumTouches())

**4.** Callback de usuário (OnCallback(), CallbackEnable())

**5.** Tratamento de interrupção (HandleInterrupt(), HandleInterruptStatic())

* _newtouch é marcado pela ISR.
* Função estática compatível com attachInterrupt() em ESP32/ESP8266/Arduino.

The background color is `#0969DA` for light mode and `#000000` for dark mode.

$${\color{red}Algo de bom\}$$
<h1 style="color:blue">text é legal</h1>

afasdf dsf asdf \
asdf asdassd 

$${\color{red}Welcome \space \color{lightblue}To \space \color{lightgreen}{github}}$$

<font color="red">This text is red!</font>
<p style="color:blue">Make this text blue.</p>

$${\color{red}This\ is\ red\ text.}$$
$${\color{blue}This\ is\ blue\ text.}$$
