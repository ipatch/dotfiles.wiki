## Definitions
* BIND - Berkley Internet Name Domain
* Forward lookup - IP addresses to known names
* Reverse lookup - known names to IP addresses

## Useful commands
To check the local `named.conf` file
```fish
named-conf /etc/bind/named.conf.local
```
To check the zones configuration file for errors
```fish
named-checkzone example.com /path/to/zone.example.com
```

## Useful Links
* [A decent walk through on setting up Bind9](https://linuxconfig.org/linux-dns-server-bind-configuration)  