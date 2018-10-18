La estructura de carpetas del proyecto debe ser:

```
.
   |-bin
   |-build
   |-documentation
   |-resources
   |-scripts
   |-src
   |---app
   |---hal
   |-----arduino-promini328
   |---mcal
   |-----atmega328p
   |---os
   |---sys
   |-----start
   |-------atmega328p
   |---util
```
hal
--
Capa de abstraccion del hardware de la plataforma. Incuye dispisitivos perifericos (led, botones, sensores, ...).

mcal
--
Capa de abstraccion del microcontrolador, incluye los perifericos del SoC (puertos, i2c, spi, adc, ...).


sys/start
--
Incluye información especifica del procesador, linker script, ficheros de start y boot.

scripts
--
Algunos scripts para ayudar en el manejo del repositorio y del proyecto.
