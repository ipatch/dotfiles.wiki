## Contents

<a id="contents"></a>

- [General Windows 10 Notes](#general-windows-10-notes)
  - [Working with Environment Variables on Windows 10](#working-with-environment-variables-on-windows-10)
  - [Working with git on Windows 10](#working-with-git-on-windows-10)
- [Working with Chocolately](#working-with-chocolately)
- [Working with PowerShell on Windows 10](#working-with-powershell-on-windows-10)
- [Working with Cmder](#working-with-cmder)
- [Working with Firefox](#working-with-firefox)
- [Working with Networking on Windows 10](#working-with-networking-in-windows-10)
  - [Connecting to a SMB share](#connecting-to-smb-share)
- [Useful Links](#useful-links)

## General Windows 10 Notes _Unsorted_ [🔝](#contents)

<a id="general-windows-10-notes"></a>

If the Windows boot process displays two different versions of Windows that can selected to boot from, and no longer want to be presented with a selection menu when booting the OS

_open the `msconfig` from the run dialog and select the boot tab from the menu, then select the proper OS to boot from_ [**learn more**](https://answers.microsoft.com/en-us/windows/forum/windows_10-windows_install-winpc/boot-after-windows-10-upgrade-shows-2-operating/593d40a2-13fc-4ec1-8165-15c470f6b1d1)

> **search engine query** windows 10 shows two windows during boot

To allow multiple RDP connections [**learn more**](http://woshub.com/how-to-allow-multiple-rdp-sessions-in-windows-10/)

To setup a hard drive / SSD for a fresh install of Windows 10, and the GUI installer has issues setting up the partitions to install Windows 10

> **search query** windows 10 we couldn't create a new partition or locate an existing one for more information, see the setup log files

Use the command prompt <kbd>shift</kbd>+<kbd>f10</kbd> from the Windows Installer USB

```shell
echo "enter disk partition tool"
diskpart
echo "select the disk to partition"
sel disk [NUM]
echo "list the partitions on the disk"
list vol
echo "select the volume to work with (if one exists)"
echo "clean the disk"
clean
echo "if using BIOS, use MBR"
convert mbr
create partition primary
active
echo "format the partition for windows 10 installation"
format quick fs=ntfs
exit
exit
echo "restart computer, and rerun the Windows 10 install process"

echo "create an image of a windows install"
dism /capture-image /imagefile:B:\install.wim /capturedir:C: /Name:"Windows 10 Custom" /compress:max
```

The Windows 10 GUI installer should now be able to install Windows 10 to the newly setup disk / partition. [**learn more**](https://answers.microsoft.com/en-us/windows/forum/windows_10-windows_install/we-couldnt-create-a-new-partition-or-locate-an/acdb1dae-01d9-44f7-846c-433e5addcfc2)

If using the above steps to flash a **custom Windows 10 install image** to a freshly setup disk, assigning a drive letter to the freshly setup volume / partition may be required to load a **wim** file to the partition

```shell
diskpart
echo "list the available volumes (eject all disks except the windows 10 installer disk)
list vol
sel vol [NUM]
echo "the assign command with no arguments will assign a drive letter"
assign
```

Once the drive / partitions have been setup, plugin the drive with the **wim** _windows image_ file, and then apply the image file to the disk _SSD_ or _HDD_ [**learn more**](https://www.tenforums.com/tutorials/84331-apply-windows-image-using-dism-instead-clean-install.html)

```shell
echo "list the contents of an image"
dism /get-wiminfo /wimfile:F:\install.wim

echo "example cmd, apply the windows image to a partition"
dism /Apply-Image /ImageFile:F:\install.wim /index:1 /ApplyDir:C:\
```

Final step, is to create a boot record for the freshly setup Windows 10 partiton / disk.

```shell
C:\Windows\System32\bcdboot C:\Windows
echo "success message"
Boot files successfully created.
```

### Upgrading hardware for Windows 10

If one wants to keep their HDD / SSD, and OS _Windows 10_ in tact and just put the drive in a new system, run the below command before inserting the drive in a system. [learn more](https://youtu.be/psuZpwk0zEE?t=402)

```shell
sysprep
```

Note, when moving a Windows install from a SATA/IDE to a different storage medium interface problems can arrise, and such it may be required to load the registry of an offline system via an install media to reset some key registry values to get the system to boot [learn more][lm1]

[lm1]: <http://www.manjeetjakhar.com/2013/09/how-to-fix-bsod-0x0000007b-on-win7-and.html>

### troubleshooting sysprep

<a name="troubleshooting-sysprep"></a>

**may 13, 2021**

recently, i wanted to create an image of my current windows 10 install, ran into several issues running sysprep.

- from what i can tell, WSL has to be uninstalled removed before sysprep will work
- also had to remove microsoft oneconnect (i have no idea what this is)

  - i had to list all packages that were installed via powershell in order to remove onecconnect and to be able to complete the sysprep process, [learn more][ul22]

[ul22]: <https://virtuallyinclined.com/2017/01/08/windows-10-appx-packages-can-break-sysprep/>

> search query `windows 7 drmv2clt.dll` [learn more][lm1]

When using `sysprep` to prepare a HDD or SDD, and if the sysprep utility outputs an error with above search term, disable above such related service then rerun the sysprep utility.

If the above error log file cannot be opened due to permissions, add the user to the administrators group, using an elevated command prompt

```shell
net localgroup Administrators [USER] /add
```

[lm1]: <https://nolabnoparty.com/en/windows-7-fatal-error-trying-sysprep-machine>


---

To remove _windows.old_ folder after a windows 10 upgrade use the **Disk Cleanup**. [learn more](https://www.cnet.com/how-to/how-to-delete-the-windows-old-folder-from-windows-10/)

### Fixing a Windows 10 install that will not boot

_my particular use case_

I installed Windows 10 on a HDD then upgraded the system to a SSD, then used GParted to copy the partitions to the SSD, however the system would not boot, and the automatic repair Wizard provided by the Windows 10 install media, could not resolve the issue.

Once in the repair console / command prompt issue the below commands to resolve 🤞 boot issues.

Use the command prompt <kbd>shift</kbd>+<kbd>f10</kbd> from the Windows Installer USB

> launch a command prompt once the setup dialog appears

```
BOOTREC /FIXMBR
BOOTREC /FIXBOOT
bootrec /scanos
BOOTREC /RebuildBcd
```

🚨 It is imperative to use a Windows install media that is **not** 1809 due to issues with the above mentioned commands.  I was able to resolve the boot issues on the Gateway EC14 using **Windows 10 1703 ISO**. [see](https://www.groovypost.com/howto/fix-windows-10-wont-boot-startup-repair-bootrec/) for more details

[additional link, more commands to issue **learn more**](https://geekermag.com/error-code-0xc0000225-windows-10/)

```shell
fix error 0xC0000225 in Windows 10
```

---

When using _rufus_ to create a bootable Windows 10 install media, rufus has an option of pressing <kbd>alt</kbd> + <kbd>e</kbd> to allow one to select creating a dual UEFI / BIOS install media if required, but it's discouraged because one should more than likely select either BIOS or UEFI but not both.

To find the _PID_ of a process using a _command prompt_ in Windows 10

```shell
sc queryex [SERVICE_NAME]
echo "example"
sc queryex wuauserv
```

To kill a _PID_ using the _number_ ID of the _PID_

```shell
taskkill /PID 4242 /F
```

To run a powershell script, ie. a file with a `.ps1` extension launch / run the script from within a powershell terminal.

> I had issues attempting to run a powershell script from a command prompt or even using **Cmder**

🚨 Pressing <kbd>control</kbd> + <kbd>shift</kbd> at the same time causes the keyboard to enter alternate chars, ie. **É** instead of **/**

To launch an _elevated_ command prompt from the _run dialog box_ <kbd>windows™️</kbd> + <kbd>r</kbd> input `cmd` and while pressing enter hold down the <kbd>shift</kbd> and <kbd>control</kbd> keys while pressing enter, and Windows should launch an elevated command prompt.

To launch the Microsoft Edge web browser from the command prompt

```
microsoft-edge:
```

To open a dialog displaying the current version of Windows

```shell
winver
```

> The above command should work in **cmd.exe**, PowerShell, and **Cmder.exe**

To check and see if there are Windows 10 updates available via a CLI

```shell
explorer ms-settings:windowsupdate
```

> The above command will launch a explorer window where windows updates can be downloaded and installed.

> ❗️ As of Windows 10 1809 I have not been able to figure out how to download and install updates via a CLI.

To see how long it took for a Windows 10 system to boot, open **Event Viewer**

<details>
<summary>📸 Event Viewer</summary>

![windows-10-boot-time](https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/windows-10-boot-time.png)

</details>

To access the emoji context menu

<kbd>Win™</kbd>+<kbd>.</kbd>

> ™️ is a reference to the **Windows** key.

To get a diagnostic report, a la **System Inoformation** on macOS on Windows™️

1. Open a _run_ dialog box
<kbd>Win™️</kbd>+<kbd>r</kbd>
2. Input **msinfo32** into the box, press **enter** and a diagnostic report of the system should display within a window.

<a id="windows-7-gneral-notes"></a>

## Windows 7 / General Notes

To enable password less login on Windows 7 [see](https://support.microsoft.com/en-us/help/324737/how-to-turn-on-automatic-logon-in-windows)

To fix boot issues using a Windows 7 install medium [learn more][lm2]

```shell
chkdsk C: /f
exit

bootrec.exe /fixmbr
bootsect.exe /nt60 all /force

bootrec.exe /rebuildbcd
```

### extending windows 7 sysprep limit

[see][lm3]

**TODO:** copy instructions from post into this document for preservation reasons.

[lm2]: <https://neosmart.net/wiki/recovering-windows-bootloader/>
[lm3]: <https://community.spiceworks.com/t/rearming-sysprep/219155/8>

### Working with environment variables on Windows 10

To set an environment variable for a running terminal session and then have it clear when the session finishes in Windows 10

```shell
set code=C:\opt\code
```

To set the value of an environment variable permanently

```shell
setx code "C:\opt\code"
```

To print the value of an environment variable

```shell
echo %HOME%
```

<a id="run-windows-10-in-virtual-box"></a>

### Running Windows 10 in VirtualBox

For a sane mouse scrolling experience within a Windows 10 virtual machine, select the standard **PS/2 Mouse**

- _Machine Settings_ → _System_ → _Motherboard_ → _Pointing Device:_ **PS/2 Mouse**

From my experience running Windows 10 in VirtualBox on a MacBook with a Retina display, ie. HiDPI, it's useful to set the resolution to 1600x1200 and scale the display to 150% so that my eyes don't pop out of my head. 🧟‍♂️.  Those settings are applied in Windows 10 itself and are unrelated to VirtualBox settings on macOS.

<a id="working-with-linux-subsystem-on-windows-10"></a>

## Working with Linux subsystem on Windows 10 _WSL_

To use Linux subsystem on Windows 10, **Developer Mode** needs to enabled, and Windows should be a **Professional** version, and _NOT_ a **Home** version.

To enable **Developer Mode**

Search for _Use developer features_ after clicking the <kbd>Win™️</kbd> key. Within the Settings window look for a radio button / toggle to enable **Developer mode**.

After **Developer mode** has been enabled then **Windows Subsystem for Linux** can be installed via the _Control Panel_ > Add / Remove Apps > Windows Apps, or via a PowerShell.

After the Distro has been installed, it will require initialization, [see](https://docs.microsoft.com/en-us/windows/wsl/initialize-distro)

To manually install a version of Linux on Windows 10 see the following [microsoft doc](https://docs.microsoft.com/en-us/windows/wsl/install-manual)

To print a list of filesystems that can be mounted on a GNU+Linux or even a **WSL**

```shell
cat /proc/filesystems
```

To mount an already mapped network share that has been mapped to a local drive letter, ie. **Z**

```
sudo mkdir /mnt/z
sudo mount -t drvfs 'Z:' /mnt/z
```

<a id="working-with-chocolately"></a>

## Working with Chocolately

To install [chocolately](https://chocolatey.org/) on Windows 10 see the chocolately website.

> chocolately can be installed via `cmd.exe` or powershell.exe just make sure the `cmd.exe` is run with elevated priviliges.

```shell
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```

> The above command is for **cmd.exe**

To paste the above command into either powershell or cmd.exe

<kbd>alt</kbd> + <kbd>␣</kbd> + <kbd>e</kbd> + <kbd>p</kbd>

A decent window size for command prompt, ie. `cmd.exe` is

**Width** 90
**Height** 30

A decent window size for power shell is

**Width** 100
**Height** 30

<a id="working-with-powershell-on-windows-10"></a>

## Working with PowerShell on Windows 10

To avoid the  **`mr-fancy-script.ps1` is not digitally signed.**

```shell
Set-ExecutionPolicy -Scope CurrentUser Bypass
```

<a id="working-with-git-on-windows-10"></a>

## Working with `git` on Windows 10

> Cannot figure out how to use `git` to clone git repositories using the **git** protocol, however **https** appears to be working. 👍 

To show the settings in a user derived git configuration file

```shell
git config --list
```

<a id="working-with-cmder"></a>

## Working with [Cmder](http://cmder.net/)

To set an alias for `git status`

```shell
alias gs=git status $*
```

To set an alias for `git push`

```shell
alias gp=git push $*
```

To refresh "shell" / environment using **cmder**

```shell
refreshenv
```

> The above command is useful when changes to such things as `PATH` have been made, and the terminal does not need to closed and reopened.

<a id="working-with-firefox"></a>

## Working with Firefox

To access a locally running app, ie. a Node.js / Express app on a local port on Windows 10

1. about:config
2. search for `ports`
3. add the below setting

```shell
network.security.ports.banned.override
```

4. Add a list of ports, ie. 4242,3000

For more information [see](https://support.mozilla.org/en-US/questions/1083282)

<a id="working-with-networking-in-windows-10"></a>

## Working with networking in Windows 10

To be able to ping a Windows host on a LAN

> Open the firewall settings, and make sure firewall settings are disabled for private networks.

<a id="connecting-to-a-smb-share"></a>

### Connecting to a SMB share

To access a SMB share on a local network in Windows 10

1. Open the **run** dialog box, ie. <kbd>™</kbd>+<kbd>.</kbd>
2. Insert the IP address of the SMB server you would like to connect to

```shell
\\[192.168.1.42]
```

The IP address of the SMB server can be specified or the local discoverable name can be used, which is preferred. ie. **mr-fancy-42-computer.local**

<strong>Ex</strong>

```shell
\\mr-fancy-computer.local
```

> Inputting `\\` is imperative to being able to connect to the share. 👍

3. A dialog box should appear, prompting for credentials.

## Useful Links [🔝](#contents)

<a name="useful-links"></a>

- [**microsoft** add startup item][ul12]
- [**youtube** ssd optimizations for windows 10 🔥][ul11] 
- [blog post, running sysprep more than 3 times on windows 10][ul7]
- [useful commands for tshooting **bootrec** issues][ul6]
- [uefi-boot from a windows 7 install iso][ul5]
- _manually restoring clonezilla disk, {.aa,.ab,.ac}_ [drbl.org FAQ][ul4]
- _converting a mbr disk to gpt_ [aomei partition assistant][ul3]
- [microsoft.com **Disk2vhd**][ul2]
- [reset windows update client settings][ul1]
- [disabling automatic updates for windows 10 using group policy](https://www.windowscentral.com/how-stop-updates-installing-automatically-windows-10)
- [**microsoft** download windows 7 ISOs](https://www.microsoft.com/en-us/software-download/windows7)
- [access network locations via command prompt and powershell](https://www.addictivetips.com/windows-tips/access-network-location-in-command-prompt-on-windows-10/)
- [mounting network locations using bash in WSL](https://social.technet.microsoft.com/Forums/windows/en-US/6535501e-220d-43d5-b954-e5679ccb0875/changing-directory-to-a-network-share-using-bash-on-windows-10)
- [docs.microsoft.com Setup SSH server](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [gallery.technet.microsoft.com | powershell script for resetting a stalled windows update process](https://gallery.technet.microsoft.com/scriptcenter/Reset-WindowsUpdateps1-e0c5eb78/view/Discussions#content)
- [microsoft.com | working with various SMB{1,2,3} protocols](https://support.microsoft.com/en-us/help/2696547/detect-enable-disable-smbv1-smbv2-smbv3-in-windows-and-windows-server)
- [cmder.net - An alternative to command prompt](http://cmder.net/)
- [chocolatey.org - Package Manager](https://chocolatey.org/)
- [microsoft.com - Windows 10 download](https://www.microsoft.com/en-us/software-download/windows10ISO)

[ul12]: <https://support.microsoft.com/en-us/windows/add-an-app-to-run-automatically-at-startup-in-windows-10-150da165-dcd9-7230-517b-cf3c295d89dd>
[ul11]: <https://www.youtube.com/watch?v=q-2cQL-Q4IM>
[ul7]: <https://system-center.me/miscellaneous/sysprep-your-windows-os-for-more-then-3-times/>
[ul6]: <https://www.pntbrother.com/fix-bootrec-rebuildbcd-fails-the-requested-system-device-cannot-be-found-windows-10-8-7/>
[ul5]: <https://www.easy2boot.com/add-payload-files/win7-uefi/>
[ul4]: <https://drbl.org/faq/fine-print.php?path=./2_System/42_manually_ntfsclone.faq#42_manually_ntfsclone.faq>
[ul1]: <https://gallery.technet.microsoft.com/scriptcenter/Reset-WindowsUpdateps1-e0c5eb78>
[ul2]: <https://docs.microsoft.com/en-us/sysinternals/downloads/disk2vhd>
[ul3]: <https://www.diskpart.com/windows-10/gptgen-windows-10-4125.html>
