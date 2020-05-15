## Definitions

- BIND - Berkley Internet Name Domain
- Forward lookup - IP addresses to known names
- Reverse lookup - known names to IP addresses

## Useful commands

To check the local `named.conf` file

```shell
named-checkconf /etc/bind/named.conf.local
```

To check the zones configuration file for errors

```fish
named-checkzone example.com /path/to/zone.example.com
```

## Useful Links

- [A decent walk through on setting up Bind9](https://linuxconfig.org/linux-dns-server-bind-configuration)
- [DigitalOcean - setup BIND9 as authoritative only server](https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-an-authoritative-only-dns-server-on-ubuntu-14-04) 
