`source`
## SSH Commands

`ssh root@ipv4`

`ssh usuario@ipv4`

`ssh -p220 usuario@ipv4`

## RPM Commands

### Listado de los paquetes instalados

`rpm -qa`

`rpm -qa | less`

### Comprobar la firma:

`rpm --checksig`

### Instalar paquetes .rpm:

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

### Más opciones:

`netstat -tanpu`

`lsoft`

`telnet`

`telnet localhost 80`

`netcat`

## Logs

`tail -f /var/log/messages`

### Correo

`cat /usr/local/assp/maillog.txt | grep ip`

`cat /var/log/exim_mainlog | grep dominio.com`

## Backups

`find /home/usuario/ -iname "backup-*.tar.gz" -type f -mtime +7 -print -delete`

## Permisos Especiales:

## Borrado de discos: