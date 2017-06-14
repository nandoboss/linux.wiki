Ver el hostname actual:

`hostname`

`hostname -f`

Cambiar el hostname:

Abrimos el siguiente archivo con el editor de texto Vi, entramos en modo INSTER pulsando la tecla “i” y editamos el archivo:

`sudo vi /etc/hostname`

A continuación pulsamos la tecla ESC para salir del modo INSERT del editor Vi y guardamos los cambios con :wq!

Reiniciamos la red:

`sudo service network restart`