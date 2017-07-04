Valores y configuraciones para los diferentes servicios.

## Perfiles en EasyApache 4:

## Apache:

El Apache en cPanel/WHM se controla a través del EasyApache en el "WebHostManager". Por eso aquella frase de que se puede complicar la administración del sistema con paneles de control un tanto "intrusivos".

### Los módulos MPM de Apache:

* MPM Prefork
* MPM Worker
* MPM Event
* MPM ITK

### Comprobar MPM de Apache:

`sudo httpd -V | grep MPM`

Timeout: Entre 20 o 30. Por defecto: 300.

## MySQL:

## PHP:

PHPHandlers:

* DSO
* CGI
* SuPHP
* FCGI

max_execution_time = 3600

## Gzip
Comprensión Gzip = 5

### Fuente:

https://wiki.mikejung.biz/Apache