## My daily [🚗er](https://everymac.com/systems/apple/macbook_pro/specs/macbook-pro-core-i7-2.3-15-iris-only-late-2013-retina-display-specs.html)
> the early 2013 MBPr model # is A1398 _Ivy Bridge_<br />
> the late 2013 MBPr model # is A1398 _Haswell_

## macOS
### Useful Links 🔗
  * [Driver Porting Basics for macOS](https://developer.apple.com/library/content/documentation/Porting/Conceptual/PortingDrivers/unix-model/unix-model.html)
  * [GitHub - AppleHardwareTest](https://github.com/upekkha/AppleHardwareTest)
  
## Linux
To find the model # of MBPr in Linux
```fish
dmidecode -s system-product-name
```

### Working with GRUB2
To install grub2 to a removable USB drive from a Live Linux USB
```fish
grub-install --target=x86_64-efi --efi-directory=/mnt/usb --boot-directory=/mnt/usb/boot --removable --modules=part_gpt --bootloader-id=grub
```
> a configuration file `grub.cfg` will be needed in order to bootstrap an ISO
```fish
grub-mkconfig -o /boot/grub/grub.cfg
```
### Working with storage
To see a partition layout of a disk
```fish
lsblk
```
To format a filesystem to a disk
```fish
mkfs.ext4 /dev/partition
```



### Working with the kernel
> a kernel module can be inserted into a running kernel with `insmod`
> a kernel module can be removed from a running kernel with `rmmod`<br />
> a kernel module is code that is inserted into and unloaded out of the static kernel image at run time.

#### The three types of modules
  1. **char module** - is a device that can be accessed like a file, stream of bytes.
  2. **block module** - block drivers have a completely different interface than char drivers.
  3. **network module**

> **char module** - synchronous<br />
> **block device** - asynchronous

> `/proc/iomem` should show what area of memory a device is occupying

To list known modules loaded in a Linux kernel
```fish
lsmod
```
To list info about a specific kernel module
```fish
modinfo <moduleName>
```
To load the **vfio** kernel module
```fish
sudo modprobe vfio
```
### Printing useful info about system hardware
To get megahertz of CPU
```fish
lscpu
```
To print a list of devices attached to the PCI bus
```fish
lspci -nn
```


### Working with processes
In UNIX / Linux a process is created using _**fork()**_ and is composed of
  * address space
  * one thread upon creation 
  * a process contains one thread
> user space programs talk to the kernel via system calls, and the kernel talks to the hardware via interrupts.

#### A simple **Hello Kernel** program
<details>
<summary> <strong>hello.c</strong> </summary>
<pre>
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
</pre>
</details>


### Troubleshooting Audio
> ALSA replaced OSS as the audio engine in Linux
To get the current version of ASLA
```fish
cat /proc/asound/version
```
To print the installed sound devices / cards on the system
```fish
cat /proc/asound/cards
```
To reload pulseaudio / ALSA sound server
```fish
pulseaudio -k; alsa force-reload
```
> `sudo` may be required for `alsa force-reload`

To reconfigure a PulseAudio sound server during runtime
see 🙈, `pacmd`

To show a list of available sound cards
```fish
aplay -l
```

> ALSA - is kernel sound mixing<br />
> PulseAudio - is user level sound mixing

To print the state of the sound system
```fish
aplay -l
```
To print the state of the sound system
```fish
pactl list
```

How to fix the distorted audio / sound playback?
> enable the following flag when launching qemu
```fish
--audio-drv-list=alsa
```

## Working with QEMU and GDB
To start qemu with gdb
```
qemu [-s/-gdb]
```
> Open GDB in a different $TERM / $SHELL and make sure the appropriate architecture is set
see [🙈](https://stackoverflow.com/questions/4896316) for more info

To print the version of Python 🐍 that GDB using
```gdb
python import sys;print sys.version
```
> The above command must be run within the **(gdb)** prompt

## Working with QEMU
To attach an iPhone / iPod within qemu
> see [🙈](https://superuser.com/questions/830890)
To launch a Windows 7 VM via qemu
```fish
qemu-system-x86_64 -m 2048 -enable-kvm -vga qxl VM/windows7.img -usbdevice tablet -monitor stdio
```


## Arch Linux
To list network interfaces on a system
```fish
ip link
```
To find wireless interface name
```fish
iw dev
```


### X11
Where is `xorg.conf` on an Arch Linux system?
> /etc/X11/xorg.conf

### Running macOS on KVM
#### Useful Links 🔗
  * [https://blog.ostanin.org/2014/02/11/playing-with-mac-os-x-on-kvm/](https://blog.ostanin.org/2014/02/11/playing-with-mac-os-x-on-kvm/)

### Useful Links 🔗
  * [Arch wiki covering MacBook 11,x](https://wiki.archlinux.org/index.php/MacBookPro11,x)
  * [GitHub wiki for broadcom webcam driver](https://github.com/patjak/bcwc_pcie/wiki)
  * [How to mount a Time Capsule volume under GNU/Linux](https://ineed.coffee/418/how-to-automatically-mount-and-umount-apple-time-capsule-on-linux/)

## TODO
 - [ ] check to see if the below statement is still valid.
> note each user space process is still limited to a 3GB of memory