# Instalar cPanel & WHM.

Es importante que durante el proceso de instalación no perdamos la conectividad con Internet. Recomendamos usar una conexión por cable durante el proceso de instalación. El tiempo estimado suele ser de unos 30 minutos aprox. dependiendo de la potencia de la máquina y de la velocidad de Internet.

**NOTAS:**

Para cPanel & WHM deberemos de crear una llave RSA de 2048 bits. Con el parámetro: `-b 2048`.

Primero de todo deberemos de instalar **CloudLinux** y **KernelCare** en el servidor antes de instalar cPanel & WHM.

## Obtener la licencia de cPanel & WHM.

Para obtener la licencia de cPanel & WHM: www.licensepal.com

Hay que tener la licencia activa y verificar la misma una vez que haya finalizado la instalación de cPanel & WHM.

## Networking Requirements.

* FQDN.

* Valid ip address, subnet address and default gateway.

* Ethernet device with a static IP & hostname.

* Disable OS Firewall.

* Disable SELinux.

## Hardware Requirements.

* Processor: 226 Mhz.

* RAM: 1GB Minimun.

* Disk Space: Minimun 20GB. 40GB recommended.

## Important.

* cPanel, Inc. designs software for commercial hosting. Therefore, we only license publicly visible, static IP addresses. We do not license dynamic, reserved, sticky, or internal IP addresses.

* We do not provide an uninstaller. If you wish to remove our software, you must reformat the server.

* Only install cPanel & WHM on a freshly-installed operating system.

* You must log in to the server as the root user in order to install cPanel & WHM. If you do not possess root-level access, contact your system administrator or hosting provider for assistance.

* We recommend that you use the cPanel & WHM installer, which installs all of the services that it requires. If you install services before you install cPanel & WHM, you will encounter compatibility issues.

* New installations of cPanel & WHM default to the fast installation mode. To disable the fast installation mode, use the steps in our Customize Your Installation documentation.

## Partitions.

## Disable OS Firewall.

`sudo iptables-save > ~/firewall.rules`

`sudo systemctl stop firewalld`

`sudo systemctl disable firewalld`

`sudo systemctl status firewalld`

## Disable SELinux permanently.

`sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config`

o

### Editamos el archivo de configuración de SELinux y ponemos: SELINUX=**disabled**.

`sudo vi /etc/selinux/config`

`# This file controls the state of SELinux on the system.`

`# SELINUX= can take one of these three values:`

`#       enforcing - SELinux security policy is enforced.`

`#       permissive - SELinux prints warnings instead of enforcing.`

`#       disabled - No SELinux policy is loaded.`

`SELINUX=disabled`

`# SELINUXTYPE= can take one of these two values:`

`#       targeted - Targeted processes are protected,`

`#       mls - Multi Level Security protection.`

`SELINUXTYPE=targeted`

### Guardamos la configuración:

`:wq`

### Hacemos un reboot a la máquina:

`reboot`

### Y a continuación verificamos el estado de SELinux mediante el siguiente comando:

`sudo getenforce`

## Pre-installation steps:

`sudo nslookup cpanel.net`

`sudo yum -y update && sudo yum install bind-utils`

`sudo echo -e "nameserver 4.2.2.1\nameserver 4.2.2.2" >> /etc/resolv.conf`

`sudo yum -y update && sudo yum -y install wget perl screen`

Ejecutar screen:

`screen`

Mostrar las sesiones actuales abiertas de screen:

`screen -ls`

Salir de screen:

`exit`

Crea una sesión de screen para poder reiniciar la instalación de cPanel & WHM más tarde y ver su estado por si cierras la ventana o pierdes la conexión.

`screen -S cpanel_install`

Para continuar la sesión anterior con screen en caso de que hayas perdido la conexión a Internet.

`screen -r cpanel_install`

## Installation cPanel & WHM.

**NOTA:** Para poder instalar cPanel & WHM correctamente es importante tener privilegios de **root** o **"UID0"**. Para poder acceder como usuario root al sistema, tecleamos el comando `su`.

`cd /home && curl -o latest -L https://securedownloads.cpanel.net/latest && sh latest`

### Durante la instalación:

Durante el proceso de instalación activaremos el servidor de dns **BIND**, el servidor de ftp **Pure-FTPD**, habilitaremos las **quotas** y la protección **cPHulk**.

## Revisión de los logs.

`tail -f /var/log/cpanel-install.log`

## Verificar la licencia.

`/usr/local/cpanel/cpkeyclt`

## Añadir puertos 2087/2086 al firewall

`sudo systemctl status firewalld.service`

`sudo systemctl enable firewalld.service`

`sudo systemctl status firewalld.service`

`sudo firewall-cmd --zone=public --add-port=2087/udp`

`sudo firewall-cmd --zone=public --add-port=2086/udp`

`sudo firewall-cmd --zone=public --add-port=2086/tcp`

`sudo firewall-cmd --zone=public –add-port=2087/tcp`

`sudo firewall-cmd --reload`

## Instalar CSF.

## Acceder a WHM.

Para acceder a WHM, introduce una de las siguientes URL en tu navegador preferido:

https://192.168.0.1:2087 — Access WHM over an encrypted connection with your IP address.
https://example.com:2087 — Access over an encrypted connection with your domain name.

## Use WHM account.

Perform the following steps:

Enter your WHM username in the Username text box.

Enter your password in the Password text box.

Click Log in.

If your server uses Two-factor authentication (2FA), perform the following additional steps:

Open your preferred 2FA appinyour smartphone to retrieve the six-digit security code.

Note:
The 2FA app generates a new six-digit security code for your cPanel account every 30 seconds.

Enter the six-digit security code that the app provides.

Note:
You must enter the security code within 30 seconds. After time expires, the app will generate a new six-digit code.

Click Continue.

## Cambiar el hostname o FQDN en cPanel & WHM.

`/usr/local/cpanel/bin/set_hostname hostname.example.com`

## Listado de software adicional a instalar en servidores con cPanel & WHM:

Instalar CloudLinux.

Instalar CloudLinux CageFS.

Instalar CloudLinux Alt Packages.

Instalar cPRemote.

Instalar Composer.

Instalar Pyxsoft Anti-Malware.

Instalar CSF.

Instalar CSF-CMC.

Instalar CSF-CMM.

Instalar CSF-CMQ.

Instalar CSF-CSE.

Instalar CSF-CXS.

Instalar Softaculous.

Instalar Attracta.

Instalar PostgreSQL.

Instalar RFX-LMD.

Instalar RFX-LSM.

Instalar RFX-PRM.

Instalar RFX-SIM.

Instalar Reglas Comodo WAF.

Opcional:

Instalar Imunify360.

Instalar RVSkin.

Instalar RVsitebuilder.

### Adicional:
https://www.tummy.com/articles/famous-dns-server/