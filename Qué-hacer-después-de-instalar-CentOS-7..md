## Documentar la información del host.

Cada vez que realizes un proceso de hardening en Linux deberas crear un nuevo documento que contenga lo siguiente:

* Nombre de la máquina.

* Dirección IP.

* Dirección MAC.

* Nombre de la persona que está haciendo el endurecimiento (lo más probable es que seas tú).

* Fecha.

* Número de activo (si estás trabajando para una empresa, tienes que incluir el número de activo que la empresa utiliza para etiquetar los hosts).

## Tratamiento de errores en RPM.

`rpm -ivh`

`rpm -e --nodeps`

`rpm -q`

`rpm -qa | grep`

## TCP_IN and TCP_OUT / UDP_IN and UDP_OUT.

**FTP access.**

20, 21.

20/TCP: FTP-Data.

**SSH Access.**

22 by default. Changue to 2220 for increase security.

**SMTP for EXIM to receive e-mail.**

25, 587

**DNS (Named), The port for your nameservers. Both TCP and UDP ports should be opened here.**

53

**Apache traffic, http and https.**

80, 443

110, 993

POP e-mail access.

143, 995

IMAP email access.

3306

MySQL. You should not open this port if you don't want to allow remote MySQL access, as most MySQL scripts are accessed locally.

2083

cPanel Access over an encrypted SSL connection.

2082

cPanel Access over an unencrypted connection.

2087

cPanel WHM Access over an encrypted SSL connection.

2086

cPanel WHM Access over an unencrypted connection.


## Remover Plymouth. 

## Compilar el Kernel.

`su - root`

### Es necesario instalar los siguientes paquetes para poder compilar el Kernel en CentOS.

`yum groupinstall "Development Tools"` # Esto asegurará que tenga todas las herramientas requeridas para la compilación.

`yum -y install hmaccalc` # Esto se requiere para proveer las herramientas capaces de calcular valores HMAC para los archivos.

`yum -y install ncurses-devel` # Esto se requiere para hacer que un comando make *config se ejecute correctamente.

`yum -y install qt-devel` # Esto solamente es necesario si desea usar make xconfig en lugar de make gconfig o make menuconfig.

Comprobar Kernel:

`uname -r`

### En caso de que se use la versión estándar del kernel. La última que compila CentOS 7 es: 

`3.10.0-514.26.2.el7.x86_64`.

`yum install kernel-devel`

### Para un núcleo con Xen:

`yum install kernel-xen-devel`

## Añadir password en GRUB.

## Encriptar el disco duro.

Puedes usar LUKS.

## Modificar fstab.

## Configurar la variable de entorno PS1.

## Desactivar SELinux.

## Configurar la red y eliminar el Network Manager.

https://ferranvillalba.wordpress.com/2017/07/15/configurar-la-red-en-centos-7-con-ip-estatica/

`sudo systemctl status NetworkManager.service`

`sudo systemctl stop NetworkManager.service`

`sudo systemctl disable NetworkManager.service`

`sudo rpm -qa | less`

`sudo rpm -q NetworkManager-team-1.4.0-20.el7_3.x86_64z`

`sudo rpm -e NetworkManager-team-1.4.0-20.el7_3.x86_64z`

`reboot `

## Instalar el repositorio EPEL.

https://github.com/nandoboss/linux/wiki/Instalar-el-repositorio-EPEL-en-CentOS-7-m%C3%A1s-cPanel-&-WHM.

## Añadir usuario.

`adduser usuario`

`passwd`

`visudo`

`## Allow root to run any commands anywhere`

`root    ALL=(ALL)       ALL`

`usuario  ALL=(All)       ALL`

## Crear llave RSA 2048 bits.

`ssh-keygen -t rsa -b 2048`

## Instalar el grupo "Development Tools".

`yum groupinstall "Development Tools"`

## Instalar htop.

`yum -y install --enablerepo=epel htop`

## Instalar paquetes extras.

`sudo yum -y install wget perl sudo lsof mtr screen nmon numactl lm_sensors smartmoontools lynis iperf logrotate gdb tcpdump strace libaio1 libaio-dev`

`sudo systemctl start smartd`

Como root:

`systemctl enable smartd on`

## Desactivar IPv6.

Ejecutar los siguientes comandos como root **"UID0"**:

`lsmod | grep ipv6`

`sudo sysctl -p`

Comprobar los valores de IPv6 de los parámetros disponibles en el kernel:

`sudo sysctl -a | grep ipv6 | more`

### Comprobar con:

`su - usuario`

`sudo ip add`

`sudo ip add | grep enp0s3`

## Configurar Locales.

## Ver servicios corriendo.

`sudo systemctl list-units`

o

`sudo systemctl | grep service | grep running`

## Eliminar Network Manager.

`sudo ps -aef | grep NetworkManager`

## Eliminar Apache 2.4

`sudo ps -aef | grep httpd`

## Eliminar Exim4.

`sudo ps -aef | grep exim4`

## Eliminar rsyslog

Si no vamos a montar un rsyslog externo lo eliminamos.

`sudo ps -aef | grep rsyslog`

## Minimize attack surface area

`rpm -qa | less`

`rpm -qa > list.txt`

o

`yum list installed >> ~/installed.txt`

`less list.txt`

o

`cat list.txt | less`

## Limitar Permisos

`echo "tty1" > /etc/securetty` y `chmod 700 /root`

`chmod -R 700 /home/usuario`

`chown root:root /etc/ssh/sshd_config`

`chmod 600 /etc/ssh/sshd_config`

`chmod 700 /var/log/audit`

`chmod 644 /etc/passwd`

`chown root:root /etc/passwd`

`chmod -R 700 /etc/skel`

`chmod 600 /etc/rsyslog.conf`

`chmod 640 /etc/security/access.conf`

`chmod 600 /etc/sysctl.conf`

`chmod 705 /usr/bin/curl`

`chmod 705 /usr/bin/perl`

`chmod 705 /usr/bin/python`

`chmod 705 /usr/bin/wget`

----------------------------
/bin/chmod 644 /etc/passwd

/bin/chmod 000 /etc/shadow

/bin/chmod 000 /etc/gshadow

chmod 644 /etc/group

chown root:root /etc/passwd

/bin/chown root:root /etc/shadow

chown root:root /etc/gshadow

/bin/chown root:root /etc/group

## Activar PAM.

## Activar TCPWrappers.


## Recursive Lookups.

`allow-recursion {localnets; };`

Las versiones más recientes de named pueden requerir de estos ajustes:

`allow-query     { any; };`

`allow-transfer  { none; };`

`allow-recursion { localhost; };`

`recursion yes;`

## MySQL

`bind-address = 127.0.0.1`

## Instalar SuPHP en cPanel & WHM.

Para aumentar la seguridad de un servidor con cPanel & WHM deberemos de instalar el **handler** SuPHP. Para ello los pasos a seguir son los siguientes:

### Recompilar Apache/PHP en EasyApache 4 en cPanel & WHM.

* Iniciar sesión en WHM o "WebHostManager".

* **Home >> Software >> EasyApache 4 (Apache Update).**

* **Begin by selecting a profile to load.** <-- Seleccionamos el perfil a cargar.

*  Click en **Start customizing based on profile.**

* En la segunda página (versión de Apache), actualiza a la última versión disponible si no está ya seleccionada. A continuación, hacer click en **"Next Step".**

* En la tercera página, EasyApache le permitirá seleccionar entre las últimas versiones de PHP que son compatibles con la instalación de cPanel de su servidor.

* En la cuarta página **(Short options list)** selecciona **"Mod suPHP"** en la parte inferior de la página y click en **“Save and Build.”**

o

`/scripts/easyapache`

### Configurar SuPHP.

### Arreglar permisos en archivos y carpetas.

`cd /var/cpanel/users/`

`/scripts/chownpublichtmls`

`for i in *;do find /home/$i/public_html -iname "*.php" -exec chmod -v 600 {} \;; find /home/$i/public_html/ -type d -exec chmod -v 711 {} \;;done`

## Restringir Core Dumps.

## ASLR.

## Comprobar cuentas sin contraseña.

`cat /etc/shadow | awk -F: '(==""){print }'`

`passwd -l usuario`

# Disable Network Protocols

`cat /etc/modprobe.d/modprobe.conf`

`echo "install dccp /bin/false" > /etc/modprobe.d/dccp.conf`

Datagram Congestion Control Protocol (DCCP) se implementa en el kernel de linux a partir de la versión Linux 2.6.14. Se recomienda desactivarlo por seguridad.

### CVE DCCP:

CVE-2017-6074 kernel: use after free in dccp protocol:
https://access.redhat.com/security/cve/cve-2017-6074

`echo "install sctp /bin/false" > /etc/modprobe.d/sctp.conf`

`echo "install rds /bin/false" > /etc/modprobe.d/rds.conf`

`echo "install tipc /bin/false" > /etc/modprobe.d/tipc.conf`

## Ver los módulos cargados en el Kernel:

`/sbin/lsmod`

## Para descargar un módulo del kernel:

`/sbin/rmmod`

echo "install dccp /bin/true" >> /etc/modprobe.d/modprobe.conf

echo "install sctp /bin/true" >> /etc/modprobe.d/modprobe.conf

echo "install rds /bin/true" >> /etc/modprobe.d/modprobe.conf

echo "install tipc /bin/true" >> /etc/modprobe.d/modprobe.conf

## Enable UMASK 077.

`perl -npe 's/umask\s+0\d2/umask 077/g' -i /etc/bashrc`

`perl -npe 's/umask\s+0\d2/umask 077/g' -i /etc/csh.cshrc`

## Identificar los binarios SUID y SGID no deseados.

## Eliminar los siguientes módulos:

`/sbin/lsmod`

`/sbin/rmmod`

`iptable_nat`

### Fuente:

https://wiki.centos.org/HowTos/OS_Protection

https://access.redhat.com/discussions/1588813

https://highon.coffee/blog/security-harden-centos-7/

https://help.directadmin.com/item.php?id=115

https://www.ndchost.com/wiki/cpanel/enable-suphp
