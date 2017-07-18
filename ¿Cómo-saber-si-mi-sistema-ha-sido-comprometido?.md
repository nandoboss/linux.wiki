## Primero de todo: ¿Porqué ha sido comprometido mi ssistema?

Para saber si nuestro servidor ha sido comprometido podemos realizar las siguientes actuaciones:

## Bruteforce SSH attacks.

Si usted detecta en los logs de su sistema ataques de fuerza bruta a través de ssh compruebe en los logs:

En CentOS:

`sudo tail -f /var/log/secure`

En Debian:

`sudo tail -f /var/log/auth.log`

## Detectar Inyecciones SQL en los logs de Apache.

`access.log` `error.log` `access.log`