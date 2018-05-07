# Table of Contents


## Useful Debian commands
* To set the timezone
```fish
dpkg-reconfigure tzdata
```

## Definitions
* dovecot - an open source pop3 / imap mail server

## Useful dovecot commands
* To install dovecot on a Debian based distro
```fish
apt-get install dovecot
```
* To print the installed version of dovecot
```fish
dovecot --version 
```
* dovecot configuration file location
> /etc/dovecot/dovecot.conf


## Useful postfix commands
To install postfix on a Debian based system
```fish
apt-get install postfix
```
To print the currently isntalled version of postfix
```fish
postconf -d | grep mail_version
```
> the main configuration files for postfix are `main.cf` and `master.cf`

To restart postfix after editing configuration files
```fish
postfix restart
/etc/init.d/postfix restart
```
To reload postfix configuration file, `main.cf`
```fish
postfix reload
```
To mail aliases edit the below file
> /etc/aliases

## Configuration settings for postfix
### SSL parameters / configuration
* **smtpd_tls_cert_file** - /etc/ssl/certs/dovecot.pem
* **smtpd_tls_key_file** - /etc/ssl/private/dovecot.pem
* **smtpd_tls_CAfile** - /etc/ssl/certs/ca-certificates.crt
* **smtp_tls_CAfile** - /etc/ssl/certs/ca-certificate.crt
* **smtpd_use_tls** - yes

## troubleshooting
> fatal: no SASL authentication mechanisms
```fish
apt-get install sasl2-bin
```
> warning: SASL: Connect to private/auth failed: No such file or directory
[see 🙈](https://www.howtoforge.com/postfix-dovecot-warning-sasl-connect-to-private-auth-failed-no-such-file-or-directory)


## terminal based email clients
* mutt
To install mutt
```fish
apt-get install mutt
```

## mutt Notes
edit the below file to set where mutt will look for the inbox
```fish
/etc/Muttrc
```

## Troubleshooting - Postfix
> When upgrading from Debian Jessie 8.x to Debian Stretch 9.x postfix was not automatically starting via systemd, ie. would not start when the server was rebooted.
To fix the above mentioned issue.

```
systemctl enable postfix@-
```

> [Thanks Kurt 👍](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=877992#40)


## Useful Links
* [VULTR 👍 - Postifx & dovecot setup](https://www.vultr.com/docs/simple-mailserver-with-postfix-dovecot-and-sieve-on-debian-9)
* [Digital Ocean - setup postfix](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-postfix-e-mail-server-with-dovecot)
* [Debian - Postfix and SASL](https://wiki.debian.org/PostfixAndSASL)
* [Debian - Maildir Configuration](https://wiki.debian.org/MaildirConfiguration)
* [Debian Mail Server with Postfix and Dovecot](https://scaron.info/blog/debian-mail-postfix-dovecot.html)
* [set up a simple mail server on Debian in 5 easy steps](https://cnedelcu.blogspot.com/2014/01/how-to-set-up-simple-mail-server-debian-linux.html)

## TODO
- [ ]flesh out table of contents!
