# Interfaz serie desde el Navegador (WEB-Serial)

A partir de Chrome 78, se incluye un **soporte experimental** para acceder al **puerto serie** desde **el navegador**. Esto permite hacer páginas web, con **interfaces HTML** para comunicarse con nuestros **dispositivos serie**, como la **FPGA** o Arduino

En este repositorio se muestran **ejemplos** de conexión con los circuitos en nuestra **FPGA**. Utilizaremos la placa [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA), pero se pueden utilizar cualquier de las FPGAs libres soportadas en Icestudio

## Configuración del WEB-Serial

Antes de probar los ejempos, hay que **configurar el navegador**, siguiendo estos pasos:

### Lanzamos el navegador

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-01.png)

### Comprobar la versión

Yo estoy usando **Chromioun 79.0.3945.79**  en **Ubuntu 18.04**. Lo podemos comprobar mirando el menú About Chromium

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-02.png)

En esta **animación** se muestra. Yo tengo el Chromium configurado en inglés

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-03.gif)

### Activar la opción Experimental Web Platform features

A fecha de hoy, el acceso al puerto serie desde el navegador es experimental, por lo que no viene activado de serie (aunque sí que estará en futuras versiones). Para activarlo hay que copiar esta URL en la barra del Chrome:

```
chrome://flags/#enable-experimental-web-platform-features
```
Al hacerlo, nos aparecerá la siguiente:

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-04.png)

En la derecha nos muestra el estado, que si no lo hemos activado anteriormente estará **deshabilitado** por defecto (Disabled). Ahora lo activamos. Vemos que cambia a **enabled**:

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-05.png)

Para que tenga efecte demos lanzar de nuevo el navegador. En la parte inferior derecha aparece un botón que nos permite hacerlo. Se nos carga de nuevo el navegador y comprobamos que la opción está habilitada (enabled). En cualquier momento la podemos deshabilitar

![](https://github.com/Obijuan/FPGA-WEB-Serial/raw/master/wiki/Configuration/Chromium-06.png)

En esta **animación** vemos cómo se hace. Apenas se tarda unos segundos:

![](https://github.com/Obijuan/FPGA-WEB-Serial/blob/master/wiki/Configuration/Chromium-07.gif)

### Probar los ejemplos

¡¡Ya tienes el navegador listo!!. El siguiente paso es probar los ejemplos. Accede su documentacion en la wiki

