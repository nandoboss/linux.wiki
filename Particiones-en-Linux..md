Hola,

Bueno reconozco que este puede ser un tema peliagudo cuando uno empieza. El como asignar correctamente las particiones en un servidor dedicado.

La mayoría de las distribuciones de Linux utiliza ext3 o ext4 como sistema de archivos en la actualidad, CentOS 7 XFS, que tiene un mecanismo de "autolimpieza" integrado para que no haya que desfragmentar. Sin embargo, para que esto funcione mejor, debe haber espacio libre entre 25-35% de la partición.

## Para montar las máquinas virtuales en VirtualBox recomiendo el siguiente esquema:

/ =

/home

/boot (No es realmente necesaria).

/tmp = 1024 o 2048.

swap = 128 o 256 actualmente. Antiguamente era x2.

## Para servidores dedicados:


## Notas:

**/home** solo hay que separarla en **equipos de escritorio**. No en servidores dedicados.

**/boot** es a menudo simplemente un directorio en la partición del disco duro principal (o sólo). Sin embargo, puede ser una partición separada. Una partición separada generalmente sólo se utiliza cuando los cargadores de arranque son incapaces de leer el sistema de archivos principal (por ejemplo, SILO no reconoce XFS) u otros problemas que los usuarios no resuelven fácilmente.

## Particionar el disco.

Para particionar el disco duro recomiendo utilizar la herramienta cfdisk o fdisk.

### Fuente:
https://en.wikipedia.org/wiki//boot/