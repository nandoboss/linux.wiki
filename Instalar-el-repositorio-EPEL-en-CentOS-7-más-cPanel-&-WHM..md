`yum -y install epel-release`

`yum repolist`

`sed -i.bak 's/enabled=1/enabled=0/g' /etc/yum.repos.d/epel.repo`

`[epel]`

`name=Extra Packages for Enterprise Linux 7 - $basearch`

`#baseurl=http://download.fedoraproject.org/pub/epel/7/$basearch`

`mirrorlist=https://mirrors.fedoraproject.org/metalink?repo=epel-7&amp;arch=$basearch`

`failovermethod=priority`

`enabled=0`

`gpgcheck=1`

`gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7`

## COMO INSTALAR UN PAQUETE USANDO EL REPO EPEL QUE ESTA DESACTIVADO.

Como tenemos desactivado el repositorio, en caso de que necesitemos algún paquete que se encuentre en este repositorio o que queramos instalarlo de él (por ejemplo iftop), deberemos usar el comando:

`yum -y install --enablerepo=epel htop`

Usar repositorios adicionales para instalar o actualizar, o mejorar versiones de software existentes en una máquina con WHM/Cpanel, puede resultar peligroso, dejar el sistema inestable e incluso no usable. En particular, Apache, Exim, MySQL o MariaDB, Perl… consulta siempre antes de iniciar una acción de ese tipo, y jamás confíes en una única fuente de información.

### Fuente:

https://tamainut.com/instalar-el-repositorio-epel-en-whmcpanel-con-centos/