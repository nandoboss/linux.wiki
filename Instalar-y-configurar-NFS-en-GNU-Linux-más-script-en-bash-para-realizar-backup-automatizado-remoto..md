NOTA: Tanto el presente tutorial, como el script en bash, ha sido pensado para OS CentOS 7 más cPanel/WHM.

Para la recuperación de desastres y las copias de seguridad del sistema, una red de área extensa (WAN) es una consideración pertinente para empresas. El tiempo de actividad del centro de datos o "uptime", que puede medirse mediante ping, así como la latencia y el rendimiento de la red.

Para medir la calidad de la red WAN podemos usar las siguientes herramientas: ping, iperf, mytraceroute "mrt".

En la infraestructura de hosting debemos tener un SDC para backups en un IDC "Internet Data Center" catalogado como TierIII o TierIV de calidad business o industrial. Los servidores de backups se montaran única y exclusivamente en RAID 10 más Hot Spare "discos de reserva" por hardware con discos SAS15k y tarjeta raid de la marca LSI o Adaptec con caché y BBU. Nada de Raid 5 y discos SATA III para ahorrar en costes. Y a poder ser bajo discos de la marca Hitachi, WD o HGST. En ningún caso Seagate. Y mucho menos los de 1TB.

* 4 para el raid 10.

* 2 para el hot spare.

* Servidores con doble fuente "PSU" de alimentación.

* Discos Hot swap.

* ACHI activado en la BIOS.

* Actualizar el firmware de los discos duros.

* Se debe tener instalado portmap.

* Para realizar backups a MySQL, es recomendable hacerlos usando la herramienta mysqldump. O con el script automysqlbackup.

Para webs estáticas: 1 backup semanal en Domingo a las 12 de la noche.

Para webs dinámicas: 1 backup diario a las 12 de la noche.

Los backups solo son para uso interno propio.

## Backup vs Redundancy.

## Full e incremental.

## Check del estado de los discos con Smartmontools:

## Check de la red:

## El script en bash excluye los siguientes directorios:

`/backup/`

`/backups`

`/cpbackup`

`/home/backup`

`/home/cprestore`

`/tmp`

`/var/lib/mysql`

`/home/mysql`

`/dev`

## He incluye los siguientes directorios:

`/bin `

`/boot`

``/etc``

`/home `

`/lib`

`/media`

`/mnt`

`/opt`

`/root`

`/sbin`

`/selinux`

`/src`

`/sys`

`/usr`

`/var`

## CentOS:

`sudo yum -y install nfs-utils`

## Debian:

`sudo apt-get install nfs-kernel-server`

## Crear directorio

`sudo mkdir /nfsroot`

## Editar /etc/exports:

`sudo vi /etc/exports`

Dicho archivo contiene una lista de recursos compartidos NFS, direcciones IP desde donde se pueden montar, tipo de acceso (solo lectura o lectura-escritura) y otras opciones de uso compartido. Supongamos que su subred IP con los servidores de Bare-Metal Restore es 192.168.5.0/24. Agregue a /etc/exports la siguiente línea:

`/nfsroot 192.168.5.0/24(ro,no_root_squash,no_subtree_check)`

## Guarde el archivo “:wq” y ejecute el siguiente comando:

`sudo exportfs -r`

## A continuación, puede iniciar el servicio NFS ejecutando el siguiente comando:

`sudo service nfs start`

## Comprobamos que el servicio nfs está activo:

`sudo service nfs status`

## Para asegurarse de que el recurso compartido NFS esté visible para el cliente, ejecute el siguiente comando en el servidor NFS:

`sudo showmount -e`

## El comando debe devolver algo como esto:

``Export list for pxeserver:``
``/nfsroot 192.168.5.0/24``

Nota:
El servicio NFS depende del servicio portmap y por lo general no funcionará si portmap no se está ejecutando. Pero esta dependencia no siempre es codificada en el script de arranque, así que a veces el script intentará iniciar el servicio NFS sin intentar averiguar si el portmap ya está iniciado y comenzarlo si no lo está. En tal caso NFS no se puede iniciar. Por lo tanto, si por alguna razón el servicio NFS no se inicia, intente iniciar portmap primero ejecutando el siguiente comando:

`sudo service portman start`

## El script en bash:

Bueno lo primero de todo para empezar a escribir un shell script para realizar un backup es pensar en la estructura de directorios que vamos a tener que incluir para poder realizar el backup.

`#!/bin/bash`

`#####################################################################`

`Script sencillo en bash para realizar full backup a través de NFS.`
`Se incluyen los siguientes directorios: /bin /boot /etc /home /lib /media /mnt /opt /root /sbin /selinux /src /sys /tmp /usr /var`
`Se excluyen los siguientes directorios:`

`/backup/,/backups,/cpbackup,/home/backup,/home/cprestore,/tmp,/var/lib/mysql,/home/mysql,/dev,/proc`

`#####################################################################`

`# Directorios a incluir para el backup.`

`backup_files="/bin /boot /etc /home /lib /media /mnt /opt /root /sbin /selinux /src /sys /tmp /usr /var"`

`# Enviar el backup al siguiente punto de montaje.`

`dest="/mnt/backup"`

`# Crear archivo y nombre de archivo.`

`day=$(date +%A)`

`hostname=$(hostname -s)`

`archive_file="$hostname-$day.tgz"`

`echo "Backup $backup_files a $dest/$archive_file"`

`date`

`echo`

`# Copia de seguridad de los archivos utilizando tar.`

`tar czf $dest/$archive_file $backup_files`

`# Imprime el mensaje del estado final.`

`echo`

`echo "¡Backup terminado!"`

`date`

`# Lista larga de archivos en $dest para comprobar el tamaño de los archivos.`

`ls -lh $dest`

### Fuente:

http://wiki.r1soft.com/display/ServerBackup/Configure+NFS+server+on+Linux

https://help.ubuntu.com/lts/serverguide/backup-shellscripts.html

http://www.onlamp.com/pub/a/linux/2003/03/06/nfs_backup.html

https://www.sdc.com.jo/english/index.php?option=com_content&task=view&id=696&Itemid=67