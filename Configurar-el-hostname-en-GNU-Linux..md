## Hay varias maneras para ver el hostname en GNU/Linux:

`hostname`

`hostname -f`

`uname -n`

`cat /proc/sys/kernel/hostname`

`sysctl kernel.hostname`

## Cambiar el hostname de forma permanente en Debian y en Ubuntu Server:

Abrimos el siguiente archivo con el editor de textos Vi, entramos en modo INSTER pulsando la tecla “i” y editamos el archivo:

`sudo vi /etc/hostname`

A continuación pulsamos la tecla ESC para salir del modo INSERT del editor Vi y guardamos los cambios con :wq!

Reiniciamos la red:

`sudo service network restart`

## Cambiar el hostname de forma permanente en CentOS:
