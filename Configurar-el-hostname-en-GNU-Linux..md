Puede ser que ha veces no nos venga configurado el hostname correctamente en nuestra máquina. Esto normalmente suele pasar cuando alquilamos un vps/vds o un servidor dedicado en modalidad no administrado. El hostname por defecto viene sin configurar y hay que proceder a realizar su correcta configuración adecuadamente y de forma permanente.

En este tutorial se enseña a configurar el hostname en GNU/Linux de forma permanente, tanto en servidores llanos, es decir, en servidores sin ningún tipo de panel de control instalado y en servidores que vengan con los siguientes paneles de control: cPanel/WHM, Plesk y DirectAdmin.

**NOTA IMPORTANTE:** Si tiene alquilado algún servidor dedicado con algún panel de control intrusivo instalado, primero instale el panel de control y, luego cambie el hostname siguiendo su documentación oficial. Siempre siguiendo la documentación oficial del propio panel de control. Nunca use la otra forma.
 
# ¿Qué es un host?

Un host es cualquier equipo que está conectado a la red y que tiene asignada una dirección IP.

## ¿Qué es el hostname?

Hostname es el programa que se utiliza para establecer o mostrar el nombre del host, dominio o nodo del sistema. Estos nombres son utilizados por muchos de los programas de red para identificar la máquina. El nombre de dominio también es utilizado por NIS/YP.

## ¿Qué es un nombre de dominio completo o (FQDN)?

## ¿Qué es un registro PTR, qué es la inversa o (rDNS), y para qué sirven?

## Hay varias maneras para ver el hostname en GNU/Linux:

`hostname`

`hostname -f`

`uname -n`

`cat /proc/sys/kernel/hostname`

`sysctl kernel.hostname`

## En servidores llanos o sin panel de control:

## Cambiar el hostname de forma permanente en Debian y en Ubuntu Server:

Tanto en Debian como en Ubuntu Server el hostname se configura de la misma forma. Puesto que Ubuntu Server es un derivado de Debian. Si sabemos configurar el hostname en Debian, también lo sabremos configurar en un Ubuntu Server.

### Paso 1: Editamos el archivo /etc/hostname

Abrimos el siguiente archivo con el editor de textos Vi, entramos en modo INSTER pulsando la tecla “i” y editamos el archivo:

`sudo vi /etc/hostname`

A continuación pulsamos la tecla ESC para salir del modo INSERT del editor Vi y guardamos los cambios con :wq!

### Paso 2: Editamos el archivo /etc/hosts

`sudo vi /etc/hosts`

### Paso 3: Reiniciamos la red:

`sudo service network restart`

### Paso 4: 

`invoke-rc.d hostname.sh start`

`invoke-rc.d networking force-reload`

`invoke-rc.d network-manager force-reload`

### Paso 5:

Ejecutar el comando `hostname` para ver si después del reload de dichos scripts los cambios han surgido efecto.

### Mediante systemd en Debian:

Paso 1:

`hostnamectl set-hostname mymachine`

NOTA: Dicha herramienta depende de dbus. Así que asegúrese de instalar dbus primero en el sistema.

### Paso 2: Reiniciar la red.

`sudo service network restart`

## Cambiar el hostname de forma permanente en CentOS 7 mediante systemd:

Para poder cambiar el hostname de forma permanente en CentOS 7, el cambio del hostname es algo diferente que en Debian 8 o Ubuntu Server.

## En servidores "no llanos" con paneles de control intrusivos:

## ¿Cómo cambiar el hostname en cPanel/WHM?

Nota: Siempre que cambie el nombre de host del servidor en cPanel/WHM, debe utilizar uno de los métodos siguientes:

### Ejemplo de cómo cambiar el hostname en cPanel/WHM mediante GUI:

Enter the new hostname in the **Setup Networking** section of WHM's **Initial Setup Wizard** interface.

Use WHM's **Change Hostname** interface (Home >> Networking Setup >> Change Hostname).

### Ejemplo de cómo cambiar el hostname en cPanel/WHM mediante CLI:

`su root`

`/usr/local/cpanel/bin/set_hostname hostname.example.com`

Cuando usted ejecuta este comando, la utilidad set_hostname realiza las siguientes acciones en cPanel/WHM:

* Actualiza el nombre de host en el archivo /etc/sysconfig/network y en el kernel.
* Actualiza la configuración de Apache del servidor.
* Actualiza la licencia de cPanel.
* Actualiza cPHulk.
* Reinicia MySQL®.
* Reconstruye la caché global de cPanel & WHM.
* Actualiza los certificados SSL de FTP, Exim, Dovecot y cPanel.

Este método garantiza que se produzcan todos los cambios necesarios en el sistema y en los servicios.

## ¿Cómo cambiar el hostname en Plesk?

## ¿Cómo cambiar el hostname en DirectAdmin?

## ¿Cómo cambiar el hostname en Webmin?

## ¿Cómo cambiar el hostname en ISPConfig?

## ¿Cómo cambiar el hostname en VestaCP?

### Fuente:

https://documentation.cpanel.net/display/ALD/The+set_hostname+Utility
https://wiki.debian.org/HowTo/ChangeHostname