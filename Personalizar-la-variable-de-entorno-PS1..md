Para shells en bash la PS1 se configura en el archivo: `~/.bashrc`

## Para saber que shell utilizamos:

`echo $SHELL`

Aunque normalmente nos vendrá la shell bash configurada ya por defecto.

## Personalizar la variable de entorno PS1

Desde la terminal:

`echo $PS1`

Hacemos un backup del archivo `~/.bashrc`

Nos situamos en el directorio `/etc`

`cd /etc`

`cp ~/.bashrc ~/.bashrc.backup`

Editamos el archivo `~/.bashrc`

`vi ~/.bashrc`

## Personalizamos la variable PS1:

`PS1='[\u@\h \W]\$ '`

## Y finalmente recargamos el entorno con:

`source ~/.bashrc`

¡Ya tenemos la variable de entorno PS1 personalizada en GNU/Linux!

NOTA: Como medida de seguridad no es aconsejable poner el PWD en la PS1. Para no mostrar el directorio en el que estamos trabajando.

En la página man de bash está el listado completo: man bash

Para generar el código base de la variable de entorno PS1 podemos utilizar los siguientes sitios web:

http://bashrcgenerator.com/

http://ezprompt.net/