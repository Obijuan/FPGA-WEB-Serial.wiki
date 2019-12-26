## Introducción

Es un ejemplo básico "hola mundo" que permite **encender/apagar el LED 0** de la placa con un botón de comprobación (checkbutton). Además, se muestra el **estado del pulsador SW1**

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-08.gif)

## Puesta en marcha

* Primero se debe configurar el navegador para permitir acceso al puerto serie: [Sigue estas instruccioneshttps://github.com/Obijuan/FPGA-WEB-Serial/wiki]()  

* Abre este **circuito** en **Icestudio** y **cárgalo** en la FPGA: [test-01.ice](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/Test-01-button-led-simple/test-01.ice)

Este es el circuito que cambia el estado del LED0 cuando se reciben los caracteres '0' ó '1' y que envía hacia el PC también los caracteres '0' y '1' al registrarse un cambio en el pulsador SW1. Está creado con los bloques de la [colección stdio](https://github.com/FPGAwars/Collection-stdio) para **entrada/salida hardware**

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-1.png)

* **Pincha** en este enlace para acceder al Test-1: [https://obijuan.github.io/FPGA-WEB-Serial/Test-01-button-led-simple/](https://obijuan.github.io/FPGA-WEB-Serial/Test-01-button-led-simple/)

Si el navegador **no soporta** el acceso al puerto serie, o **no está habilitado**, aparecerá un **mensaje de error** en rojo:

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-2.png)

Si todo ha ido bien, aparecerá una **página** como la siguiente

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-3.png)

## Accediendo a la placa

Ya está todo listo para probar la **interacción web-placa** a través del **puerto serie**

* **Conectar con la placa**

Pinchar en el **botón de conectar** y **seleccionar** en el **puerto serie** donde está conectada la FPGA. En mi ordenador Ubuntu 18.04 me sale una pantalla como esta:

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-4.png)

Hay que **seleccionar** este dispositivo y pulsar en **Connect**

```
Alhambra_II_v1.0A_-_B05-003 (ttyUSB1)
```

Ya está todo listo. El **LED 0** en la Alhambra II estará **apagado**

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-5.png)

* **Encender el LED** pinchando en el Botón de Check

Si pinchamos sobre el **Botón de Check** se **encenderá** el LED 0. Si lo desmarcamos se apagará

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-6.png)

* **Apretar el pulsador SW1**

Si ahora **apretamos el pulsador SW1** de la Alhambra II, aparecerá un '1' debajo del Estado del botón

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-7.png)

, y al soltarlo veremos '0'

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Test-1/Test-01-8.png)

En este **vídeo de Youtube** se muestra el proceso completo

[![Click to see the youtube video](http://img.youtube.com/vi/xl2i0uXy4vc/0.jpg)](https://www.youtube.com/watch?v=xl2i0uXy4vc)

