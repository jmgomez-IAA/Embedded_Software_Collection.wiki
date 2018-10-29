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

Para hacer merges de ficheros individuales de una rama a otra:
A simple command already solved the problem for me if I assume that all changes are committed in both branches A and B:

```bash
~]# git checkout A
~]# git checkout --patch B f
```

The first command switches into branch A, into where I want to merge B's version of the file f. The second command patches the file f with f of HEAD of B. You may even accept/discard single parts of the patch. Instead of B you can specify any commit here, it does not have to be HEAD.

Community edit: If the file f on B does not exist on A yet, then omit the --patch option. Otherwise, you'll get a "No Change." message.
