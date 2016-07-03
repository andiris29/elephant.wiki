### OS X EL capitan 10.11

* php5_module

`/private/etc/apache2/httpd.conf`

Uncomment the module
```conf
#LoadModule php5_module        libexec/apache2/libphp5.so
```

* php.ini

`/private/etc/php.ini.default` copy as `/private/etc/php.ini`