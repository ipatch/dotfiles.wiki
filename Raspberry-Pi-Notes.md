
## Contents

<a id="contents"></a>

- [SD Card Setup](#sd-card-setup)
  - [SD Card Setup **SSH**](#sd-card-setup-ssh)
- [First Login](#first-login)
- [Change the hostname on a Raspberry Pi](#change-the-hostname-of-a-raspberry-pi)
- [Working with networking and Raspbian Stretch](#working-with-networking-and-raspbian-stretch)
- [Resizing Partitions on a SD card running Raspbian](#raspbian-resize-partitions)
- [Build a Cross-Compile Toolchain for Raspi using docker](#cross-compile-using-docker)
- [Setup an additional `apt` source](#setup-an-additional-apt-source)
- [Using Raspberry Pi as a DVR](#using-raspi-as-a-dvr)
- [Using Raspberry Pi as a Router](#using-raspberry-pi-as-a-router)
- [Working with ext filesystems on macOS](#working-with-ext-filesystems-on-macos)
  - [Enable read & write support for ext filesystems in macOS](#enable-read-write-ext-macos)
- [Firefox](#firefox)
  - [Installing firefox quantum](#install-firefox-quantum)
  - [apt-get](#apt-get)
  - [X11 Forwarding](#x11-forwarding)
- [VNC Server Setup](#vnc-server-setup)
- [Gotchas](#gotchas)
- [Useful Links](#useful-links)
- [Kodi](#kodi)
- [Kodi **Articles**](#kodi-articles)
- [TODOs](#todos)

## SD card Setup

<a id="sd-card-setup"></a>

1. Download the Raspbian distro from the [downloads page](https://www.raspberrypi.org/downloads/raspbian/).
2. Use [Etcher](https://etcher.io/) to burn the `.img` to the SD card.

<a id="sd-card-setup-ssh"></a>

### SD card Setup _OpenSSH_

1. Place an empty file named `ssh` on the smaller **boot** partition after using **Etcher** to write the OS to the SD card. [see](https://www.raspberrypi.org/documentation/remote-access/ssh/) for more info.

```shell
touch /path/to/boot/volume/boot/ssh
```

<a id="openssh-superuser-login"></a>

### OpenSHH superuser login

To permit or allow superuser login for ssh

```shell
vim /etc/ssh/sshd_config
```

Add the below line to the above mentioned file

```conf
PermitRootLogin yes
```

<a id="first-login"></a>

## First Login

The default user for Raspbian is `pi` and the password is `raspberry`.

> If there is no keyboard  present, the pi can be directly connected to the router via ethernet, and a virtual keyboard can be installed if SSH has been enabled.

### Initial $USER setup

After logging into the pi, a **.bash_profile** can be setup to add aliases that should work with the default bash shell on the pi.  The **.bash_profile** should be initialized via UART and SSH.

#### _Optinal_ Remove unneeded programs

To remove the **wolfram-engine** and **libreoffice** components from a Raspbian install

```shell
sudo apt-get remove --purge wolfram-engine libreoffice* nuscratch
```

> IMHO both packages are bloat for a basic Raspbian install and are things I will never use.

<a id="working-with-raspbian"></a>

## Working with Raspbian

### working with raspbian / installing fish-shell from git source

### working with raspbian / installing neovim from git source

### Upgrading Raspbian > Going from Stretch to Buster

To upgrade Raspbian from **stretch** to **buster**

- Edit the below to files, and change the word `stretch` to `buster` and run the following commands [**credit**](https://www.raspberrypi.org/blog/buster-the-new-version-of-raspbian/)

```shell
/etc/apt/sources.list
/etc/apt/sources.list.d/raspi.list
sudo apt update
sudo apt dist-upgrade
```

To get a temperature reading of the CPU, GPU and RAM on a Raspberry Pi running Raspbian.

```shell
vcgencmd measure_temp
```

### Mounting filesystems with non-root user

Traditionally mounting filesystems on a *nix/BSD system has been reserved for the **root** user for security reasons.  That said, a few options to allow non-root users to mount filesystems ie. a removable SD card or USB thumb drive / disk are available.

- setup entries in **/etc/fstab**
- setup **fuse** _filesystem in userspace_ to allow users to mount personal / custom filesystems on a per user basis without compromising the initial integrity of the system.

To install **fuse** on a Debian based distro ie. Raspbian

```shell
sudo apt update; sudo apt install fuse3
```

> ❗️ Unfortunately there isn't a fuse driver that supports writing to hfs{+} filesystems.

<a id="benchmarking-on-a-raspberry-pi-running-raspbian"></a>

### Benchmarking on a Raspberry Pi running Raspbian

1. Install **sysbench** via apt

```shell
sudo apt-get install sysbench
```

2. To run the CPU benchmark

```diff
- sysbench --test=cpu --cpu-max-prime=20000 --num-threads=4 run
+ sysbench cpu --cpu-max-prime=20000 --threads=4 run  
```

<a id="working-with-dtv-tuners"></a>

## Working with DTV turners on a Raspberry Pi

As of January 12, 2019 I own a WinTV-dualHD DTV turner with a USB interface made by [hauppauge](http://www.hauppauge.com) Hauppauge provide a suite of utilities for Microsoft Windows 7 and 10 for watching over the air digital TV and along with recording TV and measure [signal strength](http://www.hauppauge.com/pages/support/support_digital_signal_monitor.html).  Unfortunately, as of January 12, 2019 there appears to be little to no support for macOS, that said, there does seem to be support for GNU+Linux distrobutions.

<a id="working-with-tigervnc-server-client"></a>

## Working with TigerVNC Server & Client

To setup a TigerVNC Server on Raspbian

1. Install TigerVNC

```shell
sudo apt-get update
sudo apt-get install tigervnc-common tigervnc-standalone-server tigervnc-viewr
```

To start a **TigerVNC** on Raspbian

```shell
vncserver -interface 192.168.[üåà].[ü¶Ñ]
```

To connect to a **TigerVNC** server from macOS over SSH

1. Create a ssh tunnel to the **TigerVNC** port

```shell
ssh -NTf -L 5901:localhost:5901 [unix_user]@[vnc_server_ip_or_hostname.local]
```

2. Launch the VNC client on macOS

```shell
vncviewer vnc_server_ip:[PORT]
```

<a id="gaming-on-a-raspberry-pi"></a>

## Gaming on a Raspberry Pi

> **search terms** retro, gaming, raspi, raspberry pi, raspberrypi, emulation station, emulationstation, emulator

### EmulationStation

- ‚ùóÔ∏è **EmulationStation** may not be able to run from within an existing X Server session, and may require being launched from a non X based terminal.

- **RetroPie** maintains an updated [fork](https://github.com/RetroPie/EmulationStation) of **EmulationStation** hosted on GitHub.

### RetroPie

- **RetroPie** can be manually installed to coexist with an existing install of Raspbian. [See](https://retropie.org.uk/docs/Manual-Installation/) for instructions on setting up **RetroPie** on Raspbian.

<a id="gaming-ps4-controller"></a>

### Working with a Playstation 4 Controller

To put a Playstation 4 controller, ie. model **CUH-2CT2U** into Bluetooth pairing mode

> Press and hold the <kbd>Playstation‚Ñ¢Ô∏è</kbd> button and the <kbd>SHARE</kbd> button on the controller simultaneously until a blue light starts flashing

<a id="change-the-hostname-of-a-raspberry-pi"></a>

## Change the hostname of a Raspberry Pi

1. Edit **/etc/hosts**
  - change the entry with **127.0.1.1** [mr-fancy-42-hostname]
2. Edit **/etc/hostname**
  - change **raspberrypi** to [mr-fancy-42-hostname]

An alternative way to change the hostname on a Raspberry Pi running Raspbian is to use **raspi-config**

```shell
sudo raspi-config
```

> Hostnames **can not** contain underscores <kbd>_</kbd>

<a id="working-with-networking-and-raspbian-stretch"></a>

## Working with networking and Raspbian Stretch

Running Raspbian based off of Debian Stretch, the below file should be edited for working with network settings.

```shell
/etc/dhcpcd.conf
```

The above mentioned file can be used to setup static IP's for both the ethernet and wireless interfaces for a Pi.

If running an older version of Raspbian, ie. Wheezy then edit the below file

```shell
/etc/network/interfaces
```

To restart the entire networking stack or just the DHCP portion

```shell
sudo systemctl restart networking
sudo systemctl restart dhcpcd
```

For more info about networking on Raspbian [see](https://raspberrypi.stackexchange.com/questions/37920/how-do-i-set-up-networking-wifi-static-ip-address/74428#74428) [and](https://raspberrypi.stackexchange.com/questions/37920/how-do-i-set-up-networking-wifi-static-ip-address)

<a id="raspbian-update-time-zone"></a>

## Update date and TZ on a Raspberry Pi running Raspbian

If the Raspberry Pi is connected to active internet connection

```shell
sudo raspi-config
```

1. Select the **Country** and then a **timezone** within the country under the **localization** settings.

<a id="connect-to-uart-on-raspi-from-macos"></a>

## Connecting to a UART interface on a Raspberry Pi running Raspbian from macOS

> 💡 If issues arise with connections / terminations using the seed studio, or you forget which wire go where, **remember** the underside of the bus pirate has the pins labeled on the PCB as described in the image below.

Make sure the below line is in the **config.txt**

```conf
enable_uart=1
```

Edit the **/boot/cmdline.txt** and add or change

```conf
console=serial0,115200 console=tty1
```

To see kernel boot messages through the console, ie. a verbose boot sequence when booting the pi, remove `quiet` from `/boot/cmdline.txt`

- [**asciinema**](https://asciinema.org/a/212988) > connecting to a Raspberry Pi using a Bus Pirate and screen.

<a id="gpio-uart-pins"></a>

### Raspberry Pi GPIO UART Pins

![raspi-gpio-uart-pins](https://i.imgur.com/p9R2fnXm.png)

> The UART interface on a Raspberry Pi needs be enabled first before being able to use it as a serial console.  The interface can be enabled using **raspi-config**

If a properly configured **FTDI** board is connected to a macOS system, and jumper wires are connected to the correct GPIO pins of the Raspberry Pi, then a serial connection can be established using **screen**

To connect to a Raspberry Pi UART using **screen** on macOS

```shell
screen /dev/tty.usbserial-[SERIAL_NUMBER] 115200
```

If properly connected one should be presented with a login prompt.

<a id="working-with-screen"></a>

### Working with screen

To detach from a **screen** session

<kbd>control</kbd>+<kbd>a</kbd> then <kbd>d</kbd>

To kill a screen session

<kbd>control</kbd>+<kbd>a</kbd> then <kbd>k</kbd>

To attach to a dettached **screen** session

```shell
screen -r
```

<a id="raspbian-resize-partitions"></a>

## Resizing partitions on a SD card running Raspbian

> This is extremely useful when building custom Linux kernels for Raspbian

The default Raspbian Stretch image has a 50MB **boot** partition, which inadequate for building custom Linux kernels for Raspbian.

> **Disclaimer** resizing the **boot** partition is a total pain the ass, that said, here is my shitty explanations on to get it done.

1. After setting up Raspbian on an microSD card the default size for the boot partition is **50MB**
> This _guide_ will attempt to explain on how to resize the **root** and **boot** partitions for Raspbian Stretch.

2. Start Raspbian on a Raspberry Pi of some sort then edit the following two files.

```conf
/boot/cmdline.txt
/etc/fstab
```

> **/etc/fstab** can not be accessed from the root partition on macOS out of the box, ie. macOS will need to have support for ext partitions.  That said, macOS does support writing to ext* file systems.

3. Change **/etc/cmdline.txt** entry from **root=PARTUUID=[HASH]-02** to

```conf
root=/dev/mmcblk0p2
```

> A default Raspbian install stores the root partition on the second partition of the uSD card.

4. Change **/etc/fstab** _PARTUUID_ entries to reflect the **/dev/mmcblk0p[1-2]** entries

> ❗️ When specifying block devices for **fstab** entries make sure to **REMOVE** the _PARTUUID_ at the beginning of the entry using a block ID.

5. After the saves have been made, attempt to boot the Raspbian system on a Pi to make sure the changes are working properly, ie. the Pi can boot.

**Update** August 2019

- backup the **boot** partition before resizing / shrinking the root partition.

> The default boot partition of a Raspbian install is formatted with a FAT32 filesystem.

Simply copy the contents of the files somewhere safe

```shell
cp -ivr /Volumes/boot/* /path/to/backup-of-raspbian-boot-vol/
```

> After the boot partition has been backed up, delete the partition, then resize the root partition to the desired size.

❗️ A MacBook with an SD card can be used in conjunction with VirtualBox to boot a GParted ISO and mount the uSD card to delete the boot partition and resize the root partition. [**see**](https://superuser.com/questions/373463/how-to-access-an-sd-card-from-a-virtual-machine) for more details on accessing the SD card port of a MacBook Pro from within a Virtual Machine.

6. Resize the **root** partition to the desired size.

> Personally I changed the default **boot** partition from 50MB to 1GB

7. Shrink the **root** partition using GParted

8. Mount the **boot** partition

```shell
mount /dev/sd[X]1 /path/to/some/mount/point
```

9. Copy the contents of the **boot** partiton to a place on the local file sytem.

```shell
cp -riv /path/to/backed/up/boot-volume/* /path/to/uSD/new/boot/volume
```

> The above steps can be peformed on a Raspberry Pi itself if two uSD cards and a uSD card reader is present.  Also GParted can be launched with X11 forwarding if need be.

<a id="raspi-soft-blocking"></a>

## Raspberry Pi Soft-blocking

To get a list of **soft-blocked** devices on a Raspberry Pi

```shell
sudo rfkill list
```

To unblock all **soft-blocked** radio devices

```shell
sudo rfkill unblock all
```

To **soft-block** a radio, ie. Bluetooth or Wi-Fi on a Raspberry Pi

```shell
sudo iwconfig wlan0 txpower off
```

<a id="disable-bluetooth-on-raspbian"></a>

## Disable Bluetooth on Raspbian

To permananetly disable bluetooth and internal wifi radios on Raspbian

1. Edit `/etc/modprobe.d/raspi-blacklist.conf`
2. Add the below lines to the file.

```conf
blacklist btbcm
blacklist hci_uart

blacklist brcmfmac
blacklist brcmutil
```

<a id="raspbian-wireless-networking"></a>

## Raspberry Pi wireless networking

If adding an additional access point to connect to ie. connecting to a new router and using **raspi-config** then **wpa** will need to be restarted.

```shell
wpa_cli -i wlan0 reconfigure
```

### mDNS Raspbian Support

Raspbian based off of Debian Stretch 9.9 should come with mDNS support of the box, but if the hostname is changed, then more than likely the pi will need to be rebooted.  mDNS support and manually be added to Raspbian

```shell
sudo apt update
sudo apt install avahi-daemon
echo "setup hostname using `rasp-config`"
```

To bring up a wireless interface on Raspbian Linux

```shell
sudo ifconfig wlan0 up
```

To bring down a wireless interface on Raspbian

```shell
sudo ifconfig wlan0 down
```

<a id="macos-xtools-raspbian"></a>

## Building a cross compile toolchain for Raspbian on macOS

> A sparse bundle disk image label can be renamed, but the image must first be mounted.

```shell
hdiutil attach /path/to/my.sparseimage
diskutil rename old_label new_label
hdiutil detach new_label
```

Then the sparseimage can be mounted or attached using the new label name.

<a id="xtools-todo"></a>

### xtools TODO

- [ ] continue working on steps to get a xtools toolchain built for Raspbian on macOS

<a id="cross-compile-using-docker"></a>

## Build a Cross-Compile Toolchain for Raspi using docker

### _Useful Links_ for building a Cross-Compile toolchain

- [raspberrypi.org **kernel building**](https://www.raspberrypi.org/documentation/linux/kernel/building.md)

<a id="setting-up-an-additional-apt-source"></a>

## Setting up an additional `apt` source

> `dirmngr` will need to be installed first before `apt-key` can add a new key to the keyring.

```shell
sudo apt-get install dirmngr
```

To install an additional key from a server

```shell
sudo apt-key adv --keyserver hkp://keyserver.mr-fancy.com:80 --recv-keys 4242424242424242
```

<strong>Example</strong>

```shell
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 379CE192D401AB61
```

<a id="using-raspi-as-a-dvr"></a>

## Using Raspberry Pi as a DVR

<strong>Software</strong>

- [tvheadend](https://github.com/tvheadend/tvheadend)

<a id="raspbian-tvheadend"></a>

### Tvheadend _Installation_

To install the bintray version Tvheadend on Raspbian **stretch** running on a Raspberry Pi

```shell
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 379CE192D401AB61
```

```shell
sudo apt-get install dirmngr
```

```shell
echo "deb https://dl.bintray.com/tvheadend/deb DISTRO REPO-COMPONENT" | sudo tee /etc/apt/sources.list.d/tvheadend.list
```

```shell
sudo apt-get update
sudo apt-get install tvheadend
```

For more info on installing a binary version of Tvheadend [see](https://tvheadend.org/projects/tvheadend/wiki/AptRepository)

<a id="raspbian-tvheadend-post-installation"></a>

### Tvheadend _Post Installation_

To access the *tvheadend* server and configure the app

```shell
http://localhost:9981
```

or

```shell
http://hostname-of-raspi.local:9981
```

<a id="using-raspberry-pi-as-a-router"></a>

## Using Raspberry Pi as a router

<a id="working-with-pihole"></a>

### Working with pihole

###### tags

- #pihole #raspberry pi #raspberrypi #web #webinterface #admin #interface

To access the pihole web admin interface

```shell
http://IP_ADDRESS_OF_RASPBERRYPI/admin
```

<strong>Example</strong>

```shell
https://10.0.1.42/admin
```

### Hardware

For my particular use case I purchased a TP-Link Archer T9UH AC 1900 Wireless USB adapter with a hardware revision of 1, ie. **US/1.0**

- **Chipset** Realtek 8814AU

> Various tp-link products can have different hardware revisisions [see](https://www.tp-link.com/us/support/faq/46/)

There is an official tp-link Linux dirver that can be found [here](https://www.tp-link.com/us/support/download/archer-t9uh/v1/#Driver) however I was unable to get it to build for Raspbian running a 4.19.x-v7+ kernel.

To get the above mentioned hardware working with a semi modern Linux kernel checkout the following GitHub repo

```shell
https://github.com/aircrack-ng/rtl8812au
```

The README in the repo contains instructions to build for both a Raspberry Pi 3b and 3b+

❗️ Modern versions of the driver have been having issues with the **Archer** wireless card(s) and until a fix is applied to the driver, it is suggested to checkout from

```shell
https://github.com/aircrack-ng/rtl8812au/commit/0eda114fda2b66682deff77b1259c0aa6d2e6206
```

See this issue [#327](https://github.com/aircrack-ng/rtl8812au/issues/327)

❗️ The driver currently also requires being built using a 32bit toolchain as a 32bit kernel module even for rpi 3b+ and rpi 4.

#### Useful Links

- [wikidevi.com](https://wikidevi.com/)
- [wikidevi.com > Archer T9UH](https://wikidevi.com/wiki/TP-LINK_Archer_T9UH)

<a id="working-with-ext-filesystems-on-macos"></a>

## Working with ext filesystems on macOS

<a id="enable-read-write-ext-macos"></a>

### To enable read & write support ext filesystems in macOS

- [**GitHub** > great repo for building ext tools](https://github.com/alperakcan/fuse-ext2)

> The above GitHub repo provides a rather lengthy install process for setting up ext fuse support on macOS; because of the lengthy setup procedure, I have [forked](https://github.com/ipatch/fuse-ext2) the project and wrote a [build script](https://github.com/ipatch/fuse-ext2/blob/master/build/macos-build-fuse-ext2-v0.0.10.sh) for macOS High Sierra.

To mount an ext file system with the newly built tools

```shell
sudo fuse-ext2 /path/to/block/device/partition /path/to/mount/point -o rw+,allow_other,uid=[USER_ID],gid=[GROUP_ID]
```

<strong>Ex</strong>

```shell
sudo fuse-ext2 /dev/disk2s2 ~/mnt/ext-fs -o rw+,allow_other,uid=501,gid=20
```

> The above command will mount the ext file system stored on the SD card for a typical Raspbian install on macOS with a standard user. To find the user ID for a particular user on macOS

```shell
id [USERNAME]
```

Now the filesystem should be available for reading and writing ✧*｡٩(ˊᗜˋ*)و✧*｡

To umount the filesystem

```shell
sudo unmount ~/mnt/ext4
```

To list the available ext filesystems on macOS

```shell
diskutil list
```

To unmount the previously mounted filesystem

```shell
umount /Users/capin/mnt/ext4
```

<a id="raspbian-firefox"></a>

## Firefox on Raspbian

<a id="install-firefox-quantum"></a>

### Installing firefox quantum

```shell
echo "deb http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/firefox.list
echo "deb-src http://ppa.launchpad.net/ubuntu-mozilla-security/ppa/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/firefox-source.list
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys A6DCF7707EBC211F
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 9BDB3D89CE49EC21
sudo apt update && sudo apt install firefox
```

<a id="raspbian-apt-get"></a>

## raspbian apt-get

If `apt-get update` errors out

```shell
rm /var/lib/apt/lists/* -vf
apt-get update
```

To get a detailed package description about an **apt** package

```shell
sudo apt-get show [PACKAGE_NAME]
```

<a id="raspbian-apt-get-setup"></a>

### Raspbian apt-get setup

> These steps are optional but help free up some space on the **root** partition

```shell
sudo apt-get remove --purge wolfram-engine
sudo apt-get clean
sudo apt-get autoremove
```

```shell
sudo apt-get remove --purge libreoffice*
sudo apt-get clean
sudo apt-get autoremove
```

<a id="raspbian-openssh-x11-forwarding"></a>

### Raspbian OpenSSH X11 Forwarding

🚨 Certain apps will require being run as root, ie. **gparted** or elese the below message will be displayed. From my emperical evidence **gparted** will not run when logging in as **pi** and then running `su -` to get be superuser.  That said, logging in as **root** via ssh allows running of gparted as root.

To troubleshoot a `Gtk-WARNING **: cannot open display: localhost:10.0`

```shell
export DISPLAY='IP:0.0'
```

> may not fix the above issue, but [see](https://superuser.com/a/392263/148584)

<a id="vnc-server-setup"></a>

## VNC Server Setup

To setup a VNC server [see](https://stackoverflow.com/a/32361133/708807)

<a id="vnc-server-setup-gotchas"></a>

## VNC Server Setup Gotchas

If a physical USB keyboard is not present install

```shell
apt-get install matchbox-keyboard
```

The matchbox-keyboard can be started from the GUI,

> Menu >> Accessories >> Keyboard

<a id="mounting-a-network-file-share"></a>

## Mounting a Network File Share

To mount a NFS Network File Share using **smbclient**

```shell
smbclient //[IP_ADDRESS_OF_NFS]/Data -U WORKGROUP
```

The stock smbclient setup on Raspbian has higher security settings than those setup on an Apple Time Capsule.  That said, the below settings can be added to **/etc/samba/smb.conf**

```shell
[global]

echo "{$USER} added settings"
echo "Experimental settings"
client use spnego = no
client ntlmv2 auth = yes
```

> The above command can be used to a network share setup in an Apple Time Capsule and should prompt for a password if one is setup for the network share.

The above command will mount a NFS share using Samba ie. the **smbclient** that is located on a host with a mount of of **/Data**.

### Troubleshooting smbclient

To troubleshoot a **smbclient** connection

```shell
smbclient -L [SERVER_IP] -U [USERNAME] -d 256
```

<a id="mount-network-shares-using-cifs"></a>

## Mounting a network share using CIFS

To mount a **Common Internet File System (CIFS)** in Linux, ie. Raspbian via a CLI

```shell
sudo mount -t cifs \
//[IP_ADDRESS_OF_NFS]/[MNT_POINT] \
/path/to/local/mnt \
-o rw,uid=1000,gid=1000 \
-o iocharset=utf8,sec=ntlm,vers=1.0
```

<a id="useful-links"></a>

## Useful Links

- [GitHub - PiCast](https://github.com/lanceseidman/picast)

<a id="useful-links-kodi"></a>

### Useful Links Kodi

- [kodi.wiki - Raspberry Pi](https://kodi.wiki/view/Raspberry_Pi)

<a id="articles-kodi"></a>

### Kodi Articles

- [kodi.wiki - Install Kodi on RasPi](https://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi)

<a id="todos"></a>

## TODOs

- [ ] **Q** what is the difference between arm32v6 & arm32v7, ie. what did _v7_ add to the arm instruction set.
