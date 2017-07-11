Hay dos formas únicas posibles de optimizar o tunear MySQL. Una es de cabeza y monitorizando la carga con el programa Zabbix y la otra forma es hacerlo con el script MySQLTuner.

Si lo haces de cabeza tienes que saber muy bien lo que haces, o en caso de que no sepas lo que haces puedes llegar a empeorar el rendimiento de MySQL.

Aunque siempre hay algunos tips generales que se pueden aplicar si estás empezando en esto del tuning de MySQL.

## Algunos tips:

* Siempre arquitectura x86_64 para aprovechar lo máximo posible la RAM. El MySQL para sistemas operativos de x86 solo mapea hasta 2GB de memoria.

* Tener la última versión disponible instalada ayuda a mejorar el rendimiento general a MySQL.

## Monitorear MySQL con Zabbix.

## Debian

En Debian, desde aptitude:

`sudo aptitude update && sudo aptitude safe-upgrade`

`sudo aptitude install mysqltuner`

`sudo mysqltuner`

## RedHat/CentOS

Desde el proyecto oficial:

`cd /sbin`

`rm -f mysqltuner.pl`

`wget -N --no-check-certificate https://raw.githubusercontent.com/major/MySQLTuner-perl/master/mysqltuner.pl`

`chmod 700 mysqltuner`

`./mysqltuner.pl`

## Localizar el archivo de configuración "my.cnf" de MySQL.

Puedes utilizar mysql más grep para encontrar el archivo de configuración. Aunque normalmente en CentOS se encuentra en el path `/etc/my.cnf` y en Debian en el siguiente path: `/etc/mysql/my.cnf `

`mysql --help | grep "Default options" -A 1`

## Algunos valores:

Estos valores son recomendables añadirlos al archivo de configuración de MySQL "my.cnf".

Es más, introducir los siguientes valores ayudara a mejorar el rendimiento de MySQL.

`#!/bin/bash`

`echo -e "collation_server = utf8_unicode_ci" >> /etc/my.cnf`

`echo -e "character-set-server = utf8" >> /etc/my.cnf`

`echo -e "init-connect='SET NAMES utf8'" >> /etc/my.cnf`

`echo -e "# Configuración de la caché y del búfer" >> /etc/my.cnf`

`echo -e "max_connections = 100" >> /etc/my.cnf`

`echo -e "query_cache_type = 1" >> /etc/my.cnf`

Para `query_cache_type` hay tres posibles opciones:

Deshabilitado: Off.

Habilitado: On.

Y 2: Bajo solicitud.

## Monitor de MySQL.

### Listar max_connections:

Para asignar el valor `max_connections` en MySQL primero se deben ver las conexiónes con el comando `SHOW STATUS;` en el monitor de MySQL.

`show variables like "max_connections";`

Por defecto viene configurado en: 100.

Se debe aumentar el valor `max_connections` **con precaución**. Normalmente no a más de 100 o 200.

Si se aumenta por un valor más alto el MySQL empezara a consumir RAM y es cuando empezaran los problemas de inestabilidad. 

**Cuidado** con asignar valores demasiado altos a MySQL.

**NOTA:** ¡Pasar el script cada 24/48 horas! ¡Mejor cada 48 horas si sois muy obsesos del tuning para que el script pueda coger mejores valores para poder afinar!

**NOTA 2:** ¡Activar el ACHI en la BIOS a través del KVM para ganar en velocidad de rotación en los discos! En algunos CPD puede que ACHI ya venga activado por defecto. No esta demás comprobarlo...



