En construcción...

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

Localizar el archivo "my.cnf"

`mysql --help | grep "Default options" -A 1`



