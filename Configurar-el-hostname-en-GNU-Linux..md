# ¿Qué es un host?

Un host es cualquier equipo que está conectado a la red y que tiene asignada una dirección IP.

## ¿Qué es el hostname?

Hostname es el programa que se utiliza para establecer o mostrar el nombre del host, dominio o nodo del sistema. Estos nombres son utilizados por muchos de los programas de red para identificar la máquina. El nombre de dominio también es utilizado por NIS/YP.

## ¿Qué es un nombre de dominio completo o (FQDN)?

## ¿Qué es un registro PTR, qué es la inversa o "rDNS", y para qué sirven?

## Hay varias maneras para ver el hostname en GNU/Linux:

`hostname`

`hostname -f`

`uname -n`

`cat /proc/sys/kernel/hostname`

`sysctl kernel.hostname`

## Cambiar el hostname de forma permanente en Debian y en Ubuntu Server:

Tanto en Debian como en Ubuntu Server el hostname se configura de la misma forma. Puesto que Ubuntu Server es un derivado de Debian. Si sabemos configurar el hostname en Debian, también lo sabremos configurar en un Ubuntu Server.

Abrimos el siguiente archivo con el editor de textos Vi, entramos en modo INSTER pulsando la tecla “i” y editamos el archivo:

`sudo vi /etc/hostname`

A continuación pulsamos la tecla ESC para salir del modo INSERT del editor Vi y guardamos los cambios con :wq!

Reiniciamos la red:

`sudo service network restart`

## Cambiar el hostname de forma permanente en CentOS 7 mediante systemd:

Para poder cambiar el hostname de forma permanente en CentOS 7, el cambio del hostname es algo diferente que en Debian 8 o Ubuntu Server.