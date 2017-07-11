En construcción...

# Instalar Zabbix en CentOS paso por paso.

* Paso 1: Instalar entorno LAMP: Linux, Apache, MySQL y PHP.
* Paso 2: Configurar repositorio Yum.
* Paso 3: Instalar Server/proxy.
* Paso 4:

## Requisitos básicos para instalar Zabbix.

Apache 2.4.

PHP 5.4.16. (PHP 7 no está soportado). 

MySQL Server/proxy.

OpenIPMI: Requerido para la compatibilidad con IPMI.

libssh2: Requerido para el soporte de SSH.

fping: Requerido para ICMP ping.

libcurl: Requerido para el monitoreo web.

libiksemel: Requerido para el soporte de Jabber.

net-snmp: Requerido para el soporte SNMP.

## Paso 1: LAMP:

Apache ya viene instalado en CentOS 7 por defecto, así que no hay que volverlo a instalar.

`sudo rpm -qa | grep httpd`

Sólo hay que verificar si el servicio está levantado correctamente.

`sudo systemctl status httpd`

En caso de que el servicio httpd no se encuentre iniciado:

`sudo systemctl start httpd`

Y para arrancarlo en el booteo:

`sudo systemctl enable httpd`

`sudo yum -y update && sudo yum install zabbix-server-mysql zabbix-web-mysql`

## Paso 2: Configurar repositorio Yum:

`rpm -ivh http://repo.zabbix.com/zabbix/3.4/rhel/7/x86_64/zabbix-release-3.4-1.el7.noarch.rpm`