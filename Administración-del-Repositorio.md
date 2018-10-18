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

Ramas
==
El proyecto se estructura en ramas. Los nombres de las ramas no llevan _ solo - se aceptan.

Siempre existira una rama master y una development. Sobre la rama master no se desarrolla y development y master deben estar sincronizadas.

git checkout -b development 
Desde la rama development se crearan subramas para desarrollar cada una de las tareas.
git checkout -b 