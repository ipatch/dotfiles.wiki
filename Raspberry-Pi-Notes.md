# Table of Contents

## Working with ext filesystems on macOS
### To enable read / write support ext filesystems in macOS
- [GitHub - great repo for building ext tools](https://github.com/alperakcan/fuse-ext2)

To mount an ext filesystem with the newly built tools
```fish
sudo mount -t fuse-ext2 /dev/disk2s2 ~/mnt/ext4
```
Now the filesystem should be available for reading and writing ✧*｡٩(ˊᗜˋ*)و✧*｡

To umount the filesystem
```fish
sudo unmount ~/mnt/ext4
``` 

```fish
brew cask install osxfuse
brew install ext4fuse
brew install ext2fuse
```
To list the available ext filesystems on macOS
```fish
diskutil list
```
Make sure a mount point is created for the filesystem, ie. `~/mnt/ext4`
Then mount the filesystem
```fish
mount -t fuse-ext2 /dev/disk2s2 ~/mnt/ext4
ext4fuse /dev/disk2s2 ~/mnt/ext4
```
To unmount the previously mounted filesystem
```fish
umount /Users/capin/mnt/ext4
```

## Firefox
### Installing firefox quantum
```fish
echo "deb http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/firefox.list
echo "deb-src http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/firefox-source.list
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A6DCF7707EBC211F
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9BDB3D89CE49EC21
sudo apt update && sudo apt install firefox
```

## Unified Remote
### Installation on Raspberry Pi
- To install go [here](https://www.unifiedremote.com/tutorials/how-to-install-unified-remote-server-deb-via-terminal)
- To start Unified Remote as a background service go here [👉](https://github.com/qbwaggle/vpnkillswitch/tree/master/urserver)

## Troubleshooting
### apt-get
If `apt-get update` errors out
```fish
rm /var/lib/apt/lists/* -vf
apt-get update
```

### X11 Forwarding
To troubleshoot a `Gtk-WARNING **: cannot open display: localhost:10.0`
```fish
export DISPLAY='IP:0.0'
```
> may not fix the above issue, but [see](https://superuser.com/a/392263/148584)


## VNC Server Setup
To setup a VNC server [see](https://stackoverflow.com/a/32361133/708807)

## Gotchas
If a physical USB keyboard is not present install
```
apt-get install matchbox-keyboard
```
The matchbox-keyboard can be started from the GUI,
> Menu >> Accessories >> Keyboard

## Useful Links
* [GitHub - PiCast](https://github.com/lanceseidman/picast)
### Kodi
* [kodi.wiki - Raspberry Pi](https://kodi.wiki/view/Raspberry_Pi)
### Kodi - Articles
* [kodi.wiki - Install Kodi on RasPi](https://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi)

## TODO
