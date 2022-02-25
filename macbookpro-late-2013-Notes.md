## Contents

<a name="contents"></a>

- [My daily driver](#my-daily-driver)
  - [Hardware](#hardware)
    - [Upgrading the SSD to an OWC Aura Pro](#upgrade-ssd-to-owc-aura-pro)
- [macOS](#macOS)
  - [Useful Links](#useful-links-macos)
- [Linux](#linux)
  - [Working with Grub2](#working-with-grub2)
    - [Useful Links for working with Grub2](#useful-links-for-working-with-grub2)
  - [Working with Storage](#working-with-storage)
    - [Useful Links **Working with Storage**](#useful-linksworking-with-storage)
  - [Working with the Kernel](#working-with-the-kernel)
    - [the three types of modules](#the-three-types-of-modules)
  - [Printing useful info about the system](#printing-useful-info-about-system-hardware)
  - [Working with processes](#working-with-processes)
    - [A simple Hello Kernel module](#simple-hello-kernel-module)
  - [Troubleshooting-audio](#troubleshooting-audio)
    - [Useful Links **Troubleshooting audio**](#useful-linkstroubleshooting-audio)
- [Working with QEMU and GDB](#working-with-QEMU-and-GDB)
- [Working with QEMU](#working-with-qemu)
  - [Useful Links **Working with QEMU**](#useful-links-working-qemu)
- [Arch Linux](#arch-linux)
  - [Useful Links **Arch Linux**](#useful-links-arch-linux)
  - [X11](#x11)
  - [Running macOS on a KVM](#running-macos-on-a-kvm)
    - [Useful Links **Running macOS on KVM**](#useful-links-running-macos-on-kvm)
- [Useful Links](#useful-links)
- [TODOs](#todos)


## My daily [🚗er](https://everymac.com/systems/apple/macbook_pro/specs/macbook-pro-core-i7-2.3-15-iris-only-late-2013-retina-display-specs.html) [Apple ⌘](https://support.apple.com/kb/SP690?locale=en_US)

<a id="my-daily-driver"></a>

> the early 2013 MBPr model # is A1398 _Ivy Bridge_<br />
> the late 2013 MBPr model # is A1398 _Haswell_

### my daily driver / Hardware

<a id="hardware"></a>

- **Network Adapter** Broadcom Corporation BCM4360 802.11ac Wireless Network Adapter, **AC 1300** ie. 1.3 Gb/s [link](https://www.broadcom.com/products/wireless/wireless-lan-infrastructure/bcm4360)
- Native screen resolution - 2880 x 1800

#### my daily driver / hardware / upgrades

in short my 2013 late macbook pro has a intel haswell i7 processor with a bga1364 socket. the same mobile i7 was used in apple computers til mid 2014. my particular model has a intel **4850hq** whereas the mid 2014 has a **4980hq** and the first versions of the [broadwell microarch][bwma] use the same **bga1364**

in a different _time line_ 🔮 it'd be fun to buy an extra board an attempt to reball / solder a broadwell i7 to see if it would work with either the 2013 or 2014 boards. and might well see if the 1GB memory chips i purchased would work as well.

#### .. / .. / .. / useful links

- replacement heatsink ifixit
  - https://www.ifixit.com/Store/Mac/MacBook-Pro-15-Inch-Retina-Late-2013-Mid-2015-Dual-Graphics-Heat-Sink/IF117-036?o=1

##### my daily driver / hardware / RAM upgrade 16gb to 32gb

pretty sure the apple board number on my logic board is `820-00426` as that's the board with a 2.3GHz i7 with 16gb RAM and a discrete GPU (dGPU).

###### .. / useful search terms & links

```
dram spd straps
```

- https://gregdavill.github.io/posts/dell-xps13-ram-upgrade/
- https://www.youtube.com/watch?v=CTsEJ49LLsQ
- https://www.youtube.com/watch?v=i0m81_7k6Hc
- https://www.youtube.com/watch?v=UIsMx28Pakg

[bwma]: <https://www.cpu-world.com/Related_CPUs/BGA1364_Broadwell.html>

#### daily driver / hardware / GPU / Nvidia dGPU GT750m

<a id="nvidia-dgpu"></a>

- dGPU > GT750m > [Nvidia Keppler](https://www.geforce.com/hardware/notebook-gpus/geforce-gt-750m/description)
- GT750m > supported tech

> It appears the Nvidia GT750m built around the Keppler architecture supports both hardware encoding and decoding for various video codecs along with support for Nvidia's CUDA toolkit.

For device matrix of Nvidia hardware that works with the CUDA toolkit provided by Nvidia [see](https://developer.nvidia.com/cuda-gpus)

##### software > dGPU > driver(s) > Nvidia web drivers for macOS

<a id="nvidia-web-drivers-macos"></a>

Apple rolls out it's own drivers for macOS, however there are alternate Nvidia developed drivers for Nvidia GPUs that work with macOS 10.13.x  for 10.14 ...that is kindof a different story at the moment.  All that said, to get the Nvidia web drivers going on macOS 10.13 _High Sierra_

1. [Download](https://www.nvidia.com/object/mac-driver-archive.html) the CUDA driver
2. [Download](https://www.insanelymac.com/forum/topic/324195-nvidia-web-driver-updates-for-macos-high-sierra-update-mar-27-2019/) _insanely mac_ the web driver

> The CUDA toolkit may need to be installed in order to install the CUDA driver. The CUDA toolkit provided by Nvidia can be installed view brew.

```shell
brew cask install nvidia-cuda
```

### hardware > Ports

My particular **late** 2013 MBP has **two** _Thunderbolt 2_ ports compatible with DisplayPort and they are the same interface as _Mini DisplayPort_.

A quick note about _Thunderbolt 2_ it doubled the bandwidth of the bus from 10GBPs to 20GBPs.  And a _DisplayPort 1.2_ interface with compatible cable should be capbable of displaying a 4K resolution image at 60Hz on a compatible screen.

### Display Assembly

<a id="display-assembly"></a>

The internal Retina LCD panel is **IPS** and has a refresh rate of 60Hz, as most if not all laptop monitors do.

There are two main manufactures of display assemblies for a MacBook Pro 2013 late model.

- Samsung
- LG 
```
echo "output of LG panel"
Color LCD 
LP154WT1-SJE1
DCN33940GMRFD4NA0
```

To determine the manufacture of the LCD display on macOS

```shell
ioreg -lw0 \
| grep \"EDID\" \
| sed "/[^<]*</s///" \
| xxd -p -r | strings -6
```

**copypasta**

```shell
ioreg -lw0 | /usr/bin/grep \"EDID\" | sed "/[^<]*</s///" | xxd -p -r | strings -6
```

> Some LCD panels are known to have a yellowish tint to them, that said macOS provides an ICC profiler adjustment utility in **System Preferences.app**.  There is another app known as **Color Sync Utility.app** that is useful for diagnosing ICC profiles for computer monitors, ie. LCD display assemblies / panels.

for a howto on replacing the physical LCD panel from the display assembly, [**youtube**][ullnk1]

[ullnk1]: <https://www.youtube.com/watch?v=46P447nrMKI>

#### Upgrading the SSD to an OWC Aura Pro

<a id="upgrade-ssd-to-owc-aura-pro"></a>

> To upgrade a MBP 2013 _late model_ to an OWC Aura Pro 2TB drive, macOS 10.13 will be required because apparently 10.12 will not recognize the drive because there is a Boot ROM Version upgrade when installing the macOS High Sierra upgrade.

- macOS Sierra 10.12
  - **Boot ROM Version** MBP112.0142.B00
  - **SMC Version (system)** 2.19f12

- macOS High Sierra 10.13
  - **Boot ROM Version** MBP112.O145.B00
  - **SMC Version (system)** 2.19f12

To print the above mentioned **Boot ROM Version** using CLI

```shell
system_profiler SPHardwareDataType
```

> After installing macOS High Sierra, ie. macOS 10.13.4 on my box, the microcode version of the Intel i7 processor went from **version 15** to **version 25**.

To print the microcode version for an Intel based Mac

```shell
sysctl -n machdep.cpu.microcode_version
```

 As of November 5th 2018 the current microcode version running on my MacBook Pro 11,3 is **26**

> macOS 10.13 can not be installed on a external disk running macOS 10.12 because when an internal disk is mounted externally the **Recovery** partition is not mounted, and macOS High Sierra can not be installed because it can't access the firmware partition. [see](https://communities.vmware.com/thread/586127) for more info.

For complete write-up of how I upgraded my 1TB SSD to a 2TB OWC Aura SSD, click [here](https://medium.com/@ipatch/macbook-pro-2tb-ssd-upgrade-793d2a1be596)

MacBook Pro 11,3 uses a non standard M.2 connector for attaching an SSD drive to the system, that said an adapter can be purchased to attach a more generic / standard interface M.2 keyed NVMe SSD to the system.

Late 2013 MacBook Pro M.2 SSD adapter, [**amazon**](https://www.amazon.com/gp/product/B01CWWAENG/)

![macbook-pro-m.2-keying](https://i.imgur.com/nUNAJZ7.png)

<a id="macos"></a>

## macOS

To print the **microcode** version of Intel CPU, ie. an i7 running within macOS

```shell
sysctl machdep.cpu.microcode_version
```

To check and see if a MacBook supports an IR remove

1. Select  > `System Preferences...`
2. Choose `Security & Privacy`
3. Click on `Advanced...`
4. If the MacBook has support for an IR remote there should be a checkbox to toggle functionality.

For more info IR support [see](https://discussions.apple.com/thread/5683758)

To determine wether macOS is using the _discrete GPU_ or the _integrated GPU_

- [apple.com - determine what apps are using _discrete_ vs _integrated_](https://support.apple.com/en-us/HT202053)

To check and see if the EFI on a Intel Mac is 32bit or 64 bit

```shell
ioreg -l -p IODeviceTree | grep firmware-abi
```

<a id="working-with-macbook-pro-keyboards"></a>

### Working with a MacBook Pro keyboards

On a modern era MacBook Pro, ie. a 2013 based Intel Mac, there are no 🙅

- <kbd>Insert</kbd>
- <kbd>Delete</kbd>
- <kbd>Page Up</kbd>
- <kbd>Page Down</kbd>
- <kbd>Home</kbd>
- <kbd>End</kbd>

See this [image](https://en.wikipedia.org/wiki/Page_Up_and_Page_Down_keys#/media/File:Insertpad.svg) a graphical representation of the **Insert Pad** keys.

To get around not having an **Insert Pad** on MacBook, the <kbd>fn</kbd> key can be used in combination with the arrow keys, <kbd>←</kbd> <kbd>↑</kbd> <kbd>→</kbd> <kbd>↓</kbd> to simulate <kbd>PgUp</kbd> and <kbd>PgDn</kbd>

To get _Windows / PC_ style _delete_ functionality on a Mac, ie. where the cursor is to the left of the text and the cursor _pulls text_ ie. deleting text, where as on a Mac the <kbd>delete</kbd> requires the cursor be to the right of the text and and then deletes text by moving the cursor to the left while delete characters it travels over.

```shell
fn + delete
```

<kbd>fn</kbd> + <kbd>delete</kbd>

To input a <kbd>Home</kbd> or <kbd>End</kbd>

<kbd>fn</kbd> + <kbd>←</kbd>
<kbd>fn</kbd> + <kbd>→</kbd>

<a id="useful-links-macos"></a>

### Useful Links 🔗 **macOS**

- [Driver Porting Basics for macOS](https://developer.apple.com/library/content/documentation/Porting/Conceptual/PortingDrivers/unix-model/unix-model.html)
- [GitHub - AppleHardwareTest](https://github.com/upekkha/AppleHardwareTest)
- [**Wikipedia** HFS+ criticisms](https://en.wikipedia.org/wiki/HFS_Plus#Criticisms)
- [**Apple** | checkcoverage.apple.com](https://checkcoverage.apple.com/)

<a id="linux"></a>
  
## Linux

> [Great 👌 explanation for contributing to the Linux kernel](https://github.com/torvalds/linux/pull/499#issuecomment-349078363)<br />

To find the model # of MBPr in Linux

```shell
dmidecode -s system-product-name
```

<a id="working-with-grub2"></a>

### Working with GRUB2

To install grub2 to a removable USB drive from a Live Linux USB

```shell
grub-install --target=x86_64-efi --efi-directory=/mnt/usb --boot-directory=/mnt/usb/boot --removable --modules=part_gpt --bootloader-id=grub
```

> a configuration file `grub.cfg` will be needed in order to bootstrap an ISO

```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

<a id="useful-links-for-working-with-grub2"></a>

#### Useful Links for working with GRUB2

- [MultiBoot USB with Grub2 - boot directly from iso files](http://www.panticz.de/MultiBootUSB)
- [GRUB 2 bootloader - Full tutorial](https://www.dedoimedo.com/computers/grub-2.html)
- [GRUB ISO boot Examples - Ubuntu](https://help.ubuntu.com/community/Grub2/ISOBoot/Examples)

<a id="working-with-storage"></a>

### Working with storage

To see a partition layout of a disk

```shell
lsblk
```

To format a filesystem to a disk

```shell
mkfs.ext4 /dev/partition
```

To convert a `.dmg` to an `.iso` follow the below steps

> Debian based distro

```shell
apt-get install dmg2img
```

```shell
dmg2img my-fancy-pants.dmg
```

> After the process completes, rename **my-fancy-pants.img** to **my-fancy-pants.iso**

```shell
mv my-fancy-pants.img my-fancy-pants.iso
```

<a id="useful-links-working-with-storage"></a>

#### Useful Links 🔗 Working with Storage

- [Arch wiki | badblocks](https://wiki.archlinux.org/index.php/Badblocks)

<a id="working-with-the-kernel"></a>

### Working with the kernel

> a kernel module can be inserted into a running kernel with `insmod`
> a kernel module can be removed from a running kernel with `rmmod`<br />
> a kernel module is code that is inserted into and unloaded out of the static kernel image at run time.

<a id="the-three-types-of-modules"></a>

#### three types of modules

1. **char module** is a device that can be accessed like a file, stream of bytes.
2. **block module** block drivers have a completely different interface than char drivers.
3. **network module**
> **char module** - synchronous<br />
> **block device** - asynchronous
> `/proc/iomem` should show what area of memory a device is occupying

To list known modules loaded in a Linux kernel

```shell
lsmod
```

To list info about a specific kernel module

```shell
modinfo <moduleName>
```

To load the **vfio** kernel module

```shell
sudo modprobe vfio
```

<a id="printing-useful-info-about-system-hardware"></a>

### Printing useful info about system hardware

To get megahertz of CPU

```shell
lscpu
```

To print a list of devices attached to the PCI bus

```shell
lspci -nn
```

<a id="working-with-processes"></a>

### Working with processes

In UNIX / Linux a process is created using _**fork()**_ and is composed of

- address space
- one thread upon creation
- a process contains one thread

> user space programs talk to the kernel via system calls, and the kernel talks to the hardware via interrupts.

<a id="simple-hello-world-module"></a>

#### A simple **Hello Kernel** program

<details>
<summary> <strong>hello.c</strong> </summary>
```c
#include <linux/init.h>
#include <linux/module.h>

static int hello_init(void){
  printk(KERN_ALERT “TEST: Hello Kernel!\n”);
return 0;
}

static void hello_exit(void) {
  printk(KERN_ALERT “EXIT: Goodbye Kernel!\n”);
}

module_init(hello_init);
module_exit(hello_exit);
```
</details>

<a id="troubleshooting-audio"></a>

### Troubleshooting Audio

> ALSA replaced OSS as the audio engine in Linux

To get the current version of ASLA

```shell
cat /proc/asound/version
```

To print the installed sound devices / cards on the system

```shell
cat /proc/asound/cards
```

To reload pulseaudio / ALSA sound server

```shell
pulseaudio -k; alsa force-reload
```

> `sudo` may be required for `alsa force-reload`

To reconfigure a PulseAudio sound server during runtime
see 🙈, `pacmd`

To show a list of available sound cards

```shell
aplay -l
```

> ALSA - is kernel sound mixing
> PulseAudio - is user level sound mixing

To print the state of the sound system

```shell
aplay -l
```

To print the state of the sound system

```shell
pactl list
```

How to fix the distorted audio / sound playback?

> enable the following flag when launching qemu

```shell
--audio-drv-list=alsa
```

<a id="useful-links-troubleshooting-audio"></a>

#### Useful Links Troubleshooting Audio

- [StackExchange - Full duplex audio](https://unix.stackexchange.com/questions/189322/how-to-troubleshoot-audio-problems-issues-in-arch)

<a id="working-with-qemu-and-gdb"></a>

## Working with QEMU and GDB

To start qemu with gdb support, ie. debugging qemu with gdb

```shell
qemu [-s/-gdb]
```

> Launch GDB in a different $TERM or $SHELL and make sure the appropriate architecture is set see [🙈](https://stackoverflow.com/questions/4896316) for more info

To print the version of Python 🐍 that GDB using

```gdb
python import sys;print sys.version
```

> The above command must be run within the **(gdb)** prompt

<a id="working-with-qemu"></a>

## Working with QEMU

To attach an iPhone or iPod within qemu

> see [🙈](https://superuser.com/questions/830890)

To launch a Windows 7 VM from QEMU

```shell
qemu-system-x86_64 -m 2048 -enable-kvm -vga qxl VM/windows7.img -usbdevice tablet -monitor stdio
```

To setup macOS within QEMU

> see [🙈](http://www.contrib.andrew.cmu.edu/~somlo/OSXKVM/)

To pass USB device through to QEMU

```shell
(qemu) usb_add host:03eb:6124
```

> You will need to find the appropriate Device ID for this work

<a id="useful-links-working-with-qemu"></a>

### Useful Links Working with QEMU

- [libvirt - A useful app for managing VM's](https://wiki.archlinux.org/index.php/libvirt)
- [KVM/QEMU hypervisor driver](http://libvirt.org/drvqemu.html)
- [A nice 👌 little write up on using macOS with qemu](https://blog.ostanin.org/2014/02/11/playing-with-mac-os-x-on-kvm/)

<a id="arch-linux"></a>

### Arch Linux

To list network interfaces on a system

```shell
ip link
```

To find wireless interface name

```shell
iw dev
```

To remove a package and all it’s dependencies

```shell
pacman -Rs <packageName>
```

<a id="useful-links-arch-linux"></a>

#### Useful Links 🔗 > Arch Linux

- [MBP 11,3 setting up Arch Linux](http://lukeluo.blogspot.com/2014/04/mac-book-pro-113-linux-customization-1.html)
- [Apple Mac EFI systems](https://help.ubuntu.com/community/UEFIBooting#Apple_Mac_EFI_systems_.28both_EFI_architecture.29)
- [Arch wiki - Broadcom wireless](https://wiki.archlinux.org/index.php/broadcom_wireless)
- [How to setup a Live USB to boot an Arch Linux ISO](https://bbs.archlinux.org/viewtopic.php?pid=1415507#p1415507)
- [Dual booting macOS and Arch Linux](http://panks.me/posts/2013/06/arch-linux-installation-with-os-x-on-macbook-air-dual-boot/)
- [Arch wiki - HiDPI explained](https://wiki.archlinux.org/index.php/HiDPI)
- [Great 👌 writeup about setting up Arch on a 💻](http://loicpefferkorn.net/2015/01/arch-linux-on-macbook-pro-retina-2014-with-dm-crypt-lvm-and-suspend-to-disk/)

<a id="x11"></a>

### X11

Where is `xorg.conf` on an Arch Linux system?

```conf
/etc/X11/xorg.conf
```

<a id="running-macos-on-kvm"></a>

### Running macOS with KVM

<a id="useful-links-running-macos-on-kvm"></a>

#### Useful Links 🔗 > Running macOS with KVM

- [blog.ostanin.org/2014/02/11/playing-with-mac-os-x-on-kvm/](https://blog.ostanin.org/2014/02/11/playing-with-mac-os-x-on-kvm/)

<a id="zombie-macbooks"></a>

## Zombie MacBooks 🧟‍♂️

<a id="troubleshooting-zombie-macbooks"></a>

### Troubleshooting Zombie MacBooks

If the computer beeps 3x _three_ times from the internal system speaker with no output on the display, and the computer has removable system RAM, then more than likely the system RAM has not been properly inserted into the system, thus the three beeps.

To boot a MacBook into **macOS Recovery** mode

<kbd>⌘</kbd> + <kbd>R</kbd>

<a id="useful-links"></a>

## Useful Links 🔗

- [Arch wiki covering MacBook 11,x](https://wiki.archlinux.org/index.php/MacBookPro11,x)
- [**GitHub** wiki for broadcom webcam driver](https://github.com/patjak/bcwc_pcie/wiki)
- [How to mount a Time Capsule volume under GNU/Linux](https://ineed.coffee/418/how-to-automatically-mount-and-umount-apple-time-capsule-on-linux/)
- [How to mount and ISO filesystem in GNU/Linux](https://www.cyberciti.biz/tips/how-to-mount-iso-image-under-linux.html)
- [How to mount DMG images within a GNU/Linux](http://slopjong.de/2013/01/22/mount-apple-disk-images-dmg-in-linux/)
- [Debian EFI mode boot on a Macbook Pro, without rEFIt](https://glandium.org/blog/?p=2830)
- [9 Linux Parted Command Examples – mkpart, mkpartfs, resize partitions](https://www.thegeekstuff.com/2011/09/parted-command-examples/)
- [LiveUSB/Guide - Gentoo wiki](https://wiki.gentoo.org/wiki/LiveUSB/Guide)
- [Set partition labels - cyberciti](https://www.cyberciti.biz/faq/linux-partition-howto-set-labels/)
- [Arch Linux BBS thread on mounting a Time Capsule](https://bbs.archlinux.org/viewtopic.php?pid=485813#p485813)
- [😬 Click at your own risk ⚠️](https://www.x.org/wiki/Building_the_X_Window_System/)

<a id="todos"></a>

## TODOs

- [x] ~~check to see if the below statement is still valid.~~

**Update** the below quoted statement only applies on the 32bit systems because 32bit systems are limited to allocating 4GB of memory, thus the max memory a user space process can occupy is 3GB because 1GB is reserved for the kernel.  That said 64bit systems can allocate a shit load more memory, ie. in the range of 16 exabytes.  Now most systems don't come close to having 16 exabytes so most hardware / software only enables certain bits for address space ~ 2^48 = 256TB / 2^42 ~ 4TB of addressable space which is done for performance reasons for modern systems.
> note each user space process is still limited to a 3GB of memory

<a id="randos"></a>

## Marlin Randos

- If needing to purchase a new Mac FWR look into a **13" mid 2014 a1502**
