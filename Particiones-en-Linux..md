Hola,

Bueno reconozco que este puede ser un tema peliagudo cuando uno empieza. El como asignar correctamente las particiones en un servidor dedicado.

## Para montar las máquinas virtuales en VirtualBox recomiendo el siguiente esquema:

/ =

/boot (No es realmente necesaria).

/tmp = 1024 o 2048.

swap = 128 o 256 actualmente. Antiguamente era x2.

## Para servidores dedicados:


## Notas:

**/home** solo hay que separarla en **equipos de escritorio**.

/boot es a menudo simplemente un directorio en la partición del disco duro principal (o sólo). Sin embargo, puede ser una partición separada. Una partición separada generalmente sólo se utiliza cuando los cargadores de arranque son incapaces de leer el sistema de archivos principal (por ejemplo, SILO no reconoce XFS) u otros problemas que los usuarios no resuelven fácilmente.

### Fuente:
https://en.wikipedia.org/wiki//boot/