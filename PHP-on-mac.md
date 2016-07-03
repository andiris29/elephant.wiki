`OS X EL capitan 10.11`

### Config apache

`/private/etc/apache2/httpd.conf`

* Enable php5_module

`#LoadModule php5_module        libexec/apache2/libphp5.so` > `LoadModule php5_module        libexec/apache2/libphp5.so`

* Config DocumentRoot

### php.ini
`/private/etc/php.ini.default` copy as `/private/etc/php.ini`

### Add 1st php file

info.php
```php
<?php phpinfo(); ?>
```

### Access
http://localhost/info.php
