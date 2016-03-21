### Customize expires strategies
```
    map $uri $expires {
        default         -1;
        ~bower_components/         1d;
        ~libs/         1d;
        ~node_modules/         1d;
    }

    expires $expires;
```