# Tutorial de OpenSSH

En construcción...

Para medir la fortaleza de tus contraseñas puedes usar los siguientes sitios online:

https://howsecureismypassword.net o http://www.passwordmeter.com

Para gestionar los passwords te recomiendo la aplicación de Llaveros en macOS o KeePass en Windows.

Para conectarte remotamente a tu máquina desde macOS puedes usar el programa iTerm2 o la misma Terminal. En Windows puedes usar el programa PuTTY.

## Instalar SSH

En caso de que no se encuentre SSH instalado en el OS, procedemos a su instalación:

Mediante apt-get:

`sudo apt-get -y install openssh-server`

O mediante aptitude:

`sudo aptitude install openssh-server`

Comprobar si se ha instalado:

`sudo ps -aef | grep ssh `

Comprobar la versión de OpenSSH:

`ssh -V`

## Hardening SSH

Para segurizar correctamente SSH es importante entender bien los diferentes tipos de ataques para este protocolo de conexión remota.

Diferentes tipos de ataques a SSH:

* Eavesdropping SSH

Para acceder remotamente a una máquina es recomendable crear un usuario sin permisos de root (UID0).

Paso 1: Creación de un nuevo usuario "non-root".

`adduser usuario`

`adduser usuario sudo`

`chmod -R 700 /home/usuario`

Paso 2: Backup, backup y más backup!

Para proceder a realizar el hardening a SSH lo primero de todo es hacer un backup a su archivo de configuración.

`cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup`

Paso 3: Edición del archivo sshd_config.

`vi /etc/ssh/sshd_config`

`PermitRootLogin no`

En vez de ir editando manualmente los cambios con el editor vi en GNU/Linux, podemos hacer un script en bash para que automatice dichos cambios de forma totalmente automática.

Deberemos usar sed para ello. 

chroot

**¿Puerto estándar o otro puerto?**

Por defecto SSH utiliza el puerto número 22. Los piratas informáticos o los crackers crean boots automatizados y los lanzan aleatoriamente contra pools enteros de IP's en Internet. Estos boots utilizan la fuerza bruta y ataques de diccionario contra contraseñas. Si da la casualidad de que algún boot automatizado pasa por su máquina o detecta que su máquina tiene configurado el puerto 22 por defecto en SSH o el 2222, dicho boot lanzara ataques dirigidos de diccionario contra su máquina para intentar obtener acceso de forma no autorizada. Usted se puede ahorrar estos ataques simplemente cambiando el puerto de escucha de SSH al número 2220. Nunca asigne el puerto número 22, ni el número 2222 a SSH.

Cambiar el puerto de SSH solo soluciona los intentos que realizan los bots.

Instalar fail2ban en Debian o Ubuntu Server.

Instalar fail2ban en cPanel/WHM con CSF/LFD.

Ocultar información del paquete en OpenSSH:

`sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config`

**Ver la versión de OpenSSH mediante Nmap:**

`sudo nmap -sS -sV -P0 IP | grep ssh`

**Ocultar el banner:**

`sudo echo 'DebianBanner no' &gt;&gt; /etc/ssh/sshd_config`

`sudo service network restart`

**Disable remote root login**

`sudo sed -ie 's/#\?PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config`

**Disable password login**

`sudo sed -ie 's/#\?PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config`

**Disable empty password login**

`sudo sed -ie 's/#\?PermitEmptyPasswords yes/PermitEmptyPasswords no/' /etc/ssh/sshd_config`

**Enable PAM**

`sudo sed -ie 's/#\?UsePAM no/UsePAM yes/' /etc/ssh/sshd_config`

**Increase key strength, once your change this regenerate your SSH host keys**

`sudo sed -ie 's/#\?ServerKeyBits 768/ServerKeyBits 2048/' /etc/ssh/sshd_config`

`sudo service ssh restart`

`sudo rm -v /etc/ssh/ssh_host*`

for t in rsa dsa; do

ssh-keygen -q -t $t -N '' -f /etc/ssh/ssh_host_${t}_key;

done

## Creación de llaves SSH

Por defecto OpenSSH crea las llaves con el algoritmo **ECDSA**.

Existen los siguientes algoritmos:

* RSA

* DSA

* ECDSA

* Ed25519

Para seleccionar el algoritmo:

Con el parámetro -t seleccionamos el algoritmo.

Con el parámetro -b seleccionamos el tamaño de la llave.

`ssh-keygen -t rsa -b 4096`

`ssh-keygen -t dsa`

`ssh-keygen -t ecdsa -b 521`

`ssh-keygen -t ed25519`

Usaremos el algoritmo ed25519 para crear la llave en nuestro server. El algoritmo ed25519 ofrece una mayor seguridad, robustez y una buena performance frente a los algoritmos ECDSA y RSA. Recomendamos altamente su uso en servidores en producción.

`ssh-keygen -t ed25519`

**Asignación de los permisos:**

`chmod 700 ~/.ssh`

`chmod 600 ~/.ssh/config `

`chmod 600 o chmod 400 ~/.ssh/authorized_keys`

**Hashing SSH**

## TCP Wrappers

## Testing SSH

Comprobar la conexión mediante telnet:

`echo quit | telnet IP 22 2>/dev/null | grep Connected`

Realizamos la conexión remota:

`ssh -p 2220 usuario@ipv4`

## Script en bash para automatizar la configuración de SSH:

* El script cambia el puerto default de ssh, que es el número 22, por el puerto número 2220 para impedir los ataques de fuerza bruta en ssh.

* Cambia el estado de PermitRootLogin yes, a PermitRootLogin no.

`#!/bin/bash`

`sed -i 's/#Port 22/Port 2220/g' /etc/ssh/sshd_config`

`sed -i 's/PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config`

`sed -i 's/#%wheel/%wheel/g' /etc/sudoers`

`sudo systemctl restart sshd.service`

### Fuente:

https://raw.githubusercontent.com/vitalk/serv-recipes/master/install/secure-ssh.sh