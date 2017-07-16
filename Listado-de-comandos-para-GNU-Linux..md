`source`

`cmp`

`wich`

`find`

`locate`

`fdisk`

`cfdisk`

`grep`

`egrep`

`chown`

`cat /proc/cpuinfo`

`cat /proc/cpuinfo | grep "model name"`

`cat /proc/meminfo`

`cat /proc/partitions`

`systemctl | grep service | grep running`

`ip addr`

`ip add`

`hostnamectl`

`df -h `

`df -i` “Ver inodos”

`du -sh /*`

`fdisk -l`

`free`

`cat /etc/fstab`

`mount`

`grep ^ListenAddress /etc/ssh/sshd_config`

`lsof -i -n -P`

`iptables -L`

`iptables -L -n -v`

`ls -la`

## SSH Commands

El comando ssh es un reemplazo seguro para los comandos rlogin, rsh y telnet. Permite iniciar sesión en una máquina remota, así como ejecutar comandos en una máquina remota.

`ssh root@ipv4`

`ssh usuario@ipv4`

`ssh -p220 usuario@ipv4`

`ssh-keygen -b 2048 -t rsa`

`ssh-copy-id usuario@hostremoto`

## RPM Commands

### Algunos hechos sobre RPM.

* RPM es gratuito y publicado bajo GPL (Licencia Pública General).
* RPM mantiene la información de todos los paquetes instalados en la base de datos /var/lib/rpm.
* RPM es la única forma de instalar paquetes bajo sistemas Linux, si ha instalado paquetes utilizando código fuente, entonces rpm no lo administrará.
* RPM trata con archivos .rpm, que contiene la información real acerca de los paquetes, tales como: qué es, de dónde proviene, información de las dependencias, información de la versión, etc.

### Hay cinco modos básicos para el comando RPM.

* Instalar: Se utiliza para instalar cualquier paquete RPM.
* Eliminar: Se utiliza para borrar, eliminar o desinstalar cualquier paquete RPM.
* Actualización: Se utiliza para actualizar el paquete RPM existente.
* Verificar: Se utiliza para consultar sobre diferentes paquetes RPM.
* Consulta: Se utiliza para la verificación de cualquier paquete RPM.

### Listado de los paquetes instalados

`rpm -qa`

`rpm -qa | less`

### Comprobar la firma:

`rpm --checksig`

### Instalar paquetes .rpm

`rpm -ivh`

### Actualizar paquetes .rpm:

`rpm -Uvh`

### Lista las dependencias:

`rpm -qpR`

## YUM Commands

## Bash History Commands

`echo $HISTFILE`

`history`

`history | grep ssh`

`export HISTTIMEFORMAT='%F %T'`

`history -c`

## Shell

`echo $SHELL`

`echo $PS1`

`echo $PS2`

`echo $PS3`

`echo $PS4`

## Ver los reboots:

`last reboot`

## Comandos de Red

`ping`

`ping -c [el número de veces]`

`traceroute`

`dig`

`nslookup`

`ifconfig`

`ifconfig eth0 | grep inet | awk '{ print 1 }'`

`ifconfig eth0 | grep inet | awk '{ print 2 }'`

`ip`

`arp`

`route`

`netstat`

`netstat -tanpu`

Verificar las conexiones TIME_WAIT:

`netstat -nat | awk '{print }' | sort | uniq -c`

`netstat -ant | grep 80 | awk ‘{print $6}’ | sort | uniq -c | sort -n`

`lsoft`

`telnet`

`telnet localhost 80`

`netcat`

## Logs

`tail -f /var/log/messages`

`/var/log/messages` en cPanel/WHM, sólo guarda los logs de las siguientes aplicaciones:

* BIND nameserver
* ProFTP FTP server
* Pure-FTP FTP server

### Correo

`cat /usr/local/assp/maillog.txt | grep ip`

`cat /var/log/exim_mainlog | grep dominio.com`

## Backups

`find /home/usuario/ -iname "backup-*.tar.gz" -type f -mtime +7 -print -delete`

## Permisos Especiales:

## Borrado de discos:

mdadm

LVM

Firewall

`sed`

`sed -i 's/=1/=0/g'`

`sed e`

`awk`

### Fuente:
https://www.gnu.org/software/sed/manual/sed.html