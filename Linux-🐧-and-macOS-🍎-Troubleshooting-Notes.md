## Working with processes
To show the process ID of a process by the _string_ name
```fish
pgrep <processName>
```
To kill a process by the name of the process
```
pkill <processName>
```
To listen to see which process ID / name is listening on a port
```fish
netstat -tulpn | grep :25
```
> _25_ denotes the port number


### strace Notes
```fish
strace /usr/bin/ld -lsasl2
```
```fish
ln -s /usr/local/lib/libsasl2.so /usr/lib/libsasl2.so
```
```fish
/usr/bin/ld -lsasl2
```
---
To trace system calls from commands, ie,
```fish
strace df -h
```
To trace Linux Process PID
```fish
strace -p 42
```
To get a summary of a Linux process
```fish
strace -c -p 42
```
To print instruction pointer during system call
```fish
strace -i df -h
```
To show time of day for each output line
```fish
strace -t df -h
```


## Useful Links
* [some commands working with strace](http://forum.directadmin.com/showthread.php?t=42397)
* some useful commands when working with strace, see [🙈](https://www.tecmint.com/strace-commands-for-troubleshooting-and-debugging-linux/)
* [StackExchange QnA - recovering from a grub rescue crash](https://unix.stackexchange.com/a/148042/33002)
* [Ubuntu.com - Grub2 Troubleshooting](https://help.ubuntu.com/community/Grub2/Troubleshooting)