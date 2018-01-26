## Useful dovecot commands
* To install dovecot on a Debian based distro
```fish
apt-get install dovecot
```
* To print the installed version of dovecot
```fish
dovecot --version 
```

## Useful postfix commands
To install postfix on a Debian based system
```fish
apt-get install postfix
```
```fish
postconf -d | grep mail_version
```
To restart postfix after editing configuration files
```fish
postfix restart
/etc/init.d/postfix restart
```
To reload postfix configuration file, `main.cf`
```fish
postfix reload
```

## Configuration settings for postfix
### SSL parameters / configuration
* **smtpd_tls_cert_file** - /etc/ssl/certs/dovecot.pem
* **smtpd_tls_key_file** - /etc/ssl/private/dovecot.pem
* **smtpd_tls_CAfile** - /etc/ssl/certs/ca-certificates.crt
* **smtp_tls_CAfile** - /etc/ssl/certs/ca-certificate.crt
* **smtpd_use_tls** - yes

## terminal based email clients
* mutt
To install mutt
```fish
apt-get install mutt