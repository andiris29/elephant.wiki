### Config httpd.conf

`/private/etc/apache2/httpd.conf`

* `#ServerName www.example.com:80` > `ServerName localhost`
* `DocumentRoot "/Library/WebServer/Documents"` > `DocumentRoot "/xxx"`
* `User _www` > `User i068020`

### Start server
```
sudo apachectl -k stop
sudo apachectl -k start
sudo apachectl -k restart
```

### Access

http://localhost/
