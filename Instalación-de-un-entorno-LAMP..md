En construcción...

## ¿Qué es LAMP?

**LAMP** son las siglas en inglés de **Linux**, **Apache**, **MySQL** y **PHP**. Mediante la combinación de estás tecnologías podemos montar un servidor web tanto para entorno de desarrollo como para entorno de proudcción 100% profesional, estable y seguro. Aunque esto último ya depende más de la capacidad técnica del propio sysadmin y de si hace o no la instalación y configuración de forma chapuzera o bien echa...

Cuando instalemos el entorno LAMP tenemos que medir si queremos más seguridad o más rendimiento para nuestro proyecto. Hay que hacer un balance medio. ¿Qué queremos más seguridad o más rendimiento? Por ejemplo: Si instalamos el módulo mod_php "DSO" en php ganaremos en recursos pero perderemos en seguridad. Actualmente se está instalando **FastCGI** o **PHP-FPM**. Antes se instalaba el **mod_php "DSO"**. En apache también disponemos de varios módulos de multi procesamiento o **"MPM"**. Actualmente Event es el que más se usa si queremos ganar en rendimiento. Con el **"MPM ITK"**, todavía en fase experimental, ganamos en seguridad y también en rendimiento, pues dicho módulo permite ejecutar cada **"Virtual Host"** bajo un **"UID"** y **"GID"** separados.  

## Entorno de desarrollo y entorno de producción.

## Instalar el OS base.

### ¿Qué es el sistema operativo base?

Para poder instalar un entorno LAMP necesitaremos una distro GNU/Linux para entorno de servidor y con soporte "LTS" como puede ser: Debian, Ubuntu Server, RedHat, CentOS o SuSE.

Deberemos de realizar una instalación **"Minimal"**, es decir, sin entorno gráfico y solo los paquetes necesarios, y a continuación instalar los compiladores, las librerías y los módulos que requiera dicho proyecto. Normalmente en los servidores compartidos de hosting se suelen poner niveles de seguridad bastante estrictos al compartir el mismo servidor con otras webs.

En el **OS base** habría que instalar el siguiente software:

* Flex

* Los compiladores de C y C++.

En CentOS basta con instalar el grupo **"Development Tools"** mediante **YUM**. ¿Qué es lo que instala el grupo Development Tools en CentOS? Pues instala lo siguiente:

* flex
* gcc c/c++ compiler
* redhat-rpm-config
* strace
* rpm-build
* make
* pkgconfig
* gettext
* automake
* strace64
* gdb
* bison
* libtool
* autoconf
* gcc-c++ compiler
* binutils and all dependencies.

`sudo yum groupinstall 'Development Tools'`

## Instalar el plugin fastestmirror.

`sudo yum install yum-plugin-fastestmirror`

### Editar /etc/yum/pluginconf.d/fastestmirror.conf

`sudo vi /etc/yum/pluginconf.d/fastestmirror.conf`

`[main]`

`verbose = 0`

`socket_timeout = 3`

`enabled = 1`

`hostfilepath = /var/cache/yum/timedhosts.txt`

`maxhostfileage = 1`

## Cambiar el hostname.

`sudo vi /etc/sysconfig/network`

`sudo service network restart`

## Instalar Apache 2.4

CentOS:

`sudo yum clean all && sudo yum -y update`

`sudo yum -y install httpd`

`sudo firewall-cmd --permanent --add-port=80/tcp`

`sudo firewall-cmd --permanent --add-port=443/tcp`

`sudo firewall-cmd --reload`

`sudo systemctl start httpd`

`sudo systemctl enable httpd`

`sudo systemctl status httpd`

### Configurar Apache.

### Los VirtualHost.

### ¿Cómo elegir un MPM?

Actualmente se está usando el MPM Event para montar servidores web bajo Apache. **MPM Event** es el módulo de **Apache** que actualmente ofrece un mayor rendimiento. Bastante similar a la velocidad de despacho que puede alcanzar el webserver ligero **Nginx**. **Nginx** es ideal para servir contenido estático.

Por defecto en **Apache** viene configurado el **MPM** **Prefork**.

## Comprobar el MPM:

`sudo httpd -V | grep MPM`

`sudo httpd -V`

`sudo vi /etc/httpd/conf.modules.d/00-mpm.conf`

### Los diferentes MPM de Apache.

## Algunos valores para FastCGI.

## Instalar MySQL.

Es necesario instalar el MySQL antes que el PHP. Pues PHP requiere librerías de MySQL para funcionar correctamente.

`sudo yum -y install mysql-server`

## Instalar MariaDB.

`sudo yum remove mysql-server`

`sudo yum -y install mariadb-server`

## Instalar PHP-FPM.

### Instalar EPEL.

`sudo yum -y install epel-release`

`sudo sed -i.bak 's/enabled=1/enabled=0/g' /etc/yum.repos.d/epel.repo`

`sudo yum repolist`

`sudo yum -y install --enablerepo=epel paquete`

`sudo yum --enablerepo=epel update`

### Instalar REMI.

`sudo wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm`

`sudo rpm -Uvh remi-release-7*.rpm`

`sudo sed -i.bak 's/enabled=1/enabled=0/g' /etc/yum.repos.d/remi.repo`

`sudo yum repolist`

`sudo yum -y install --enablerepo=remi paquete`

`sudo yum --enablerepo=remi update`

### Instalar paquetes con el repo EMI:

`sudo yum --enablerepo=remi install`

### La base:

`sudo yum install php-fpm mod_fastcgi`

### Módulos:

`php-pear php-pdo php-mysqlnd php-gd php-mbstring php-xml mod_ssl`

`sudo yum -y install --enablerepo=epel php-mcrypt`

`sudo vi /etc/httpd/conf.d/php.conf`

`<FilesMatch \.php$>`

`#   SetHandler application/x-httpd-php`

`    SetHandler "proxy:fcgi://127.0.0.1:9000"`

`</FilesMatch>`

`sudo systemctl start php-fpm.service`

`sudo systemctl enable php-fpm.service`

`sudo systemctl restart httpd.service`

### Sobre php-mysqlnd.

php-mysqlnd es el nuevo reemplazo de php-mysql.

php-mysqlnd is the better choice. It is a drop-in replacement for the php-mysql extension. Here you can find more information about it.

Excerpt from the above-mentioned link:

The mysqlnd library is highly optimized for and tightly integrated into PHP. The MySQL Client Library cannot offer the same optimizations because it is a general-purpose client library.

The mysqlnd library is using PHP internal C infrastructure for seamless integration into PHP. In addition, it is using PHP memory management, PHP Streams (I/O abstraction) and PHP string handling routines. The use of PHP memory management by mysqlnd allows, for example, memory savings by using read-only variables (copy on write) and makes mysqlnd apply to PHP memory limits. Additional advantages include:

* Powerful plugin API to extend feature set
* Asynchronous, non-blocking queries
* 150+ performance statistics
* Powerful plugins

`sudo systemctl start php-fpm`

`sudo systemctl enable php-fpm`

Created symlink from /etc/systemd/system/multi-user.target.wants/php-fpm.service to /usr/lib/systemd/system/php-fpm.service.

## Instalar phpMyAdmin.

Por defecto en CentOS 7 no viene el paquete de phpMyAdmin en yum. Lo instalamos mediante el repo EPEL.

`sudo yum --enablerepo=epel update && yum -y install --enablerepo=epel phpmyadmin`

## Instalar Pure-FTPd.

`sudo yum --enablerepo=epel update && sudo yum --enablerepo=epel -y install pure-ftpd`

`sudo vi /etc/pure-ftpd/pure-ftpd.conf`

`sudo systemctl start pure-ftpd`

`sudo systemctl enable pure-ftpd`

### Añadir reglas en firewalld:

`sudo firewall-cmd --add-service=ftp --permanent`

`sudo firewall-cmd --reload `

Si tienes el SELinux activado en CentOS 7:

`sudo setsebool -P ftpd_full_access on`

## Instalar Webmin:

### Descargamos el paquete .rpm de Webmin en el path `/var/tmp` :

`cd /var/tmp`

`sudo wget http://prdownloads.sourceforge.net/webadmin/webmin-1.850-1.noarch.rpm`

### Descargamos la llave:

`sudo wget http://www.webmin.com/jcameron-key.asc`

### Se aplica la llave:

`sudo rpm --import jcameron-key.asc`

### Instalamos las dependencias para Webmin:

`sudo yum -y update && sudo yum -y install perl perl-Net-SSLeay openssl perl-IO-Tty perl-Encode-Detect`

`sudo yum clean all`

### Instalamos Webmin:

`sudo rpm -U webmin-1.850-1.noarch.rpm`

### Abrimos el puerto 10000 para Webmin en el firewall:

`sudo firewall-cmd --permanent --add-port=10000/tcp`

### Hacemos un reload de las reglas del firewall:

`sudo firewall-cmd --reload`

## Trucos:

`sudo echo "ServerName localhost" >> /etc/httpd/conf.d/servername.conf`

`sudo echo '<?php phpinfo(); ?>' > /var/www/html/info.php `

### Fuente:

https://www.kutukupret.com/2016/06/04/centos-7-apache-event-mpm-with-php-fpm/