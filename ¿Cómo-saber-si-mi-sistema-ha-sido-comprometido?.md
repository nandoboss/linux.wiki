## Primero de todo: ¿Por qué ha sido comprometido mi sistema?

* No se han aplicado las actualizaciones ni los parches de seguridad correspondientes.

* El OS no ha sido correctamente segurizado.

* No se han actualizado los CMS.

* Uso de themes o plugins en los CMS "nulled".

* En caso de que sea un desarrollo propio el programador no ha pasado una auditoría o un test de intrusión de forma regular.

Para saber si nuestro servidor ha sido comprometido podemos realizar las siguientes actuaciones:

## Bruteforce SSH attacks.

Si usted detecta en los logs de su sistema ataques de fuerza bruta a través de ssh compruebe en los logs:

En CentOS:

`sudo tail -f /var/log/secure`

En Debian:

`sudo tail -f /var/log/auth.log`

## Detectar una posible inundación SYN Flood.

`sudo netstat -ant | grep SYN_RECV | wc -l`

## Detectar Inyecciones SQL en los logs de Apache.

`access.log` `error.log` `access.log`

## ¿Es posible pillar al ciberdelincuente?

No. Lo más probable es que el cibedelincuente, en caso de que se trate de un ataque deliverado, use una VPN más TOR y su dirección IP sea de otro país. En otras palabras. No es posible identificar a un posible atacante mediante los logs del sistema. Pero si podemos aprovechar los logs para saber como nos han entrado y poder proteger mejor nuestro sistema.

### Fuente:

http://www.debian.org/doc/manuals/securing-debian-howto/ch12.en.html#s-vulnerable-system