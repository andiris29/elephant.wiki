### Config httpd.conf

`/private/etc/apache2/httpd.conf`

* `ServerName localhost`
* `DocumentRoot "/Library/WebServer/Documents"`

### Start server
```
sudo apachectl -k stop
sudo apachectl -k start
sudo apachectl -k restart
```

### Access

http://localhost/
