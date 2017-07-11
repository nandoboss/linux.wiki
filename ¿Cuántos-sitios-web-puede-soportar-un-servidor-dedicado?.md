En construcción...

Bueno. Está es la pregunta del millón. Desde un sólo sitio web o hasta 1.000 sitios web más o menos. Depende de los tipos de web y de si son estáticas o son dinámicas. Aunque si queremos ofrecer un servicio de calidad y sin hacer overselling lo recomendable suele ser meter unas 150 cuentas o 200 cuentas de hosting por servidor dedicado más o menos. Menos que más. Y ir monitorizando la carga con el comando `top` o `htop`.

Para que el servidor pueda soportar unas 150 o 200 cuentas debe de estar bien afinado y optimizado. Implementar sistemas de chaching como Memcached u otros ayudara en gran medida.

También cambiar Apache por el fork LiteSpeed en cPanel/WHM.

O cambiar el MPM Prefor de Apache a MPM Event.

O instalar Nginx con algún plugin de terceros a través del EasyApache en cPanel/WHM.

Para empezar podemos alquilar un servidor con la siguiente configuración.

CPU: Single QuadCore.

RAM: 16GB DDR3 1333Mhz ECC. Intentar que no sea la "ValueRAM" de Kingston a ser posible. Samsung ATP mejor. Kingston es muy genérico.

Discos:

Sistema RAID 10 más "+ 2 discos de spare" por hardware con caché y BBU.

Otra opción sería: