<a id="contents"></a>

## Contents

- [General homebrew usage](#general-homebrew-usage)
- [Troubleshooting brew](#troubleshooting-brew)
- [Installing homebrew or Linuxbrew](#brew-install-linuxbrew)
  - [Installing Linuxbrew on Raspbian](#brew-install-linuxbrew-on-raspbian)
- [Generating a list of installed packages](#brew-generate-install-package-list)
- [Homebrew Cask Installation](#brew-cask-installation)
  - [Homebrew Cask Versions](#homebrew-cask-versions)
- [Setup a multi user brew environment on macOS](#brew-multi-user-brew-environment-on-macos)
  - [Troubleshooting multi user brew environment](#brew-tshoot-multi-user-env)
- [Working with Python 2 or 3](#brew-working-with-python-2-3)
  - [Initial Setup](#brew-python-initial-setup)
  - [Python Useful Links](#brew-python-useful-links)
- [Build time options / parameters](#brew-build-time-options)
- [Working with homebrew casks](#working-with-homebrew-casks)
- [Homebrew Cask](#homebrew-cask)
  - [Homebrew Cask **Installation**](#homebrew-cask-installation)
- [Working with Python **2.x / 3.x**](#working-with-python-2-3)
  - [Python **Useful Links**](#python-useful-links)
- [Build time options / parameters](#build-time-options)
- [Working with Homebrew or Linuxbrew formula](#homebrew-linuxbrew-working-with-formula)
- [Useful Links](#brew-useful-links)
- [TODOs](#brew-todos)

<a id="brew-general-usage"></a>

## General homebrew `brew` & `cask` usage

To generate a list of files asosciated with a homebrew formula

```shell
brew ls -v [NAME_OF_FORMULA]
```

> Homebrew / Linuxbrew provides analytics for monitoring Homebrew usage out of the box

To status if Homebrew analytics is enabled

```shell
brew analytics
```

To **disable** Homebrew Linuxbrew analytics

```shell
brew analytics off
```

To remove soure tarballs and downloaded `.DMGs` for homebrew and cask

```shell
brew cleanup
brew cask cleanup
```

...will remove downloaded tarballs and image files stored within the below directory on macOS.

```shell
$HOME/Library/Caches/Homebrew
```

To print the location / directory where homebrew is storing tarballs for downloaded / installed apps.

```shell
brew --cache
```

The above command should print the output of the location of the tarballs, ie.

```shell
/home/$USER/.cache/Homebrew
```

To show outdated formula for homebrew

```shell
brew outdated
brew cask outdated --greedy
```

> A lot of formula installed with `cask` update themeselves, but can also be updated with the `--greedy` flag.

```shell
brew cask upgrade --greedy
```

To print a list of **taps** sourced for homebrew usage

```shell
brew tap
```

To print a pretty 💋 list of installed Homebrew formula and their dependencies in a graphical format

```shell
brew deps --tree --installed
```

To (re)compile a program from source, ie. Vim

```shell
brew -v reinstall --build-from-source vim
```

[More information](https://docs.brew.sh/Taps) for working with taps

## Troubleshooting brew

<a name="brew-troubleshooting"></a>

for reasons unbenounced to me, brew does not install the latest version of Xcode cli tools (CLT) and apple app store or apple softwareupdate cli tools do not install the latest version of the Xcode CLT(s) either. to get around this **1.** remove the old version of xcode cli tools as described in the ouput of `brew` then download the xcode clt dmg, and issue should be resolved. **for a complete troubleshooting session, see the [homebrew discussion thread][ul1] i started**

[ul1]: <https://github.com/Homebrew/discussions/discussions/1445>

### Troubleshooting Linuxbrew

**Hyper specific** to a particular use case of mine, I had an old install of hombrew, and always got a warning about _-proto_ related packages that was super annoying, just for the fact of filling up the screen with warning messages.  Apparently linuxbrew has undergone some changes that old installs have to be manually upgraded to stop the warning messages from being printed to STDOUT _standard out_. [learn more](https://github.com/Linuxbrew/homebrew-xorg/issues/452#issuecomment-452072248)

If a brew service has _yellow_ status text then more than likely the service has started but _brew_ does not know what is wrong with the service.

```shell
brew services list
brew services stop [MR_FANCY_SERVICE]
brew services start [MR_FANCY_SERVICE]
```

To post a log to **gist.github.com**

```shell
brew gist-logs [FORMULA_NAME]
```

To manually view, _install_ and _test_ logs accompanied with a brew formula

```shell
cd ~/Library/Logs/Homebrew/[FORMULA]
```

On a box with linuxbrew install and test logs are located in

```conf
~/.cache/Homebrew/Logs/[FORMULA]
```

<a id="brew-install-linuxbrew"></a>

## Installing Homebrew Linuxbrew

<a id="brew-install-linuxbrew-on-raspbian"></a>

### Installing Linuxbrew on Raspbian

- [ ] TODO Complete instructions on installing Linuxbrew on Raspbian

<a id="brew-generate-install-package-list"></a>

## Generating a list of installed packages, ie. formula and casks

```shell
brew bundle
```

To overwrite an existing `Brewfile`

```shell
brew bundle --force dump
```

<a id="brew-cask-installation"></a>

## Homebrew Cask Installation

To install Homebrew-Cask via [Homebrew](http://brew.sh)

```shell
brew tap caskroom/cask
```

> **Homebrew-Cask** has recently been migrated to the **Homebrew** umbrella on github, ie. `Homebrew/homebrew-cask` whereas the "main" formula are located at `Homebrew/homebrew-core` on github.

<a id="homebrew-cask-versions"></a>

### [Homebrew-Cask Versions](https://github.com/caskroom/homebrew-versions) Installation

To install the above mentioned repo

```shell
brew tap caskroom/versions
```

To install a cask from caskroom/versions/hyper-canary

```shell
brew cask install hyper-canary
```

<a id="troubleshooting-homebrew-cask"></a>

### Troubleshooting Homebrew-Cask

[**GitHub** > macOS Security with casks](https://github.com/Homebrew/homebrew-cask/blob/master/doc/faq/the_app_cant_be_opened.md)

<a id="brew-multi-user-environment-on-macos"></a>

## Setup a multi user brew environment on macOS

### Update November 2019

❗️ See [this](https://stackoverflow.com/a/52708983/708807) stackoverflow answer for using access control lists on macOS for setting up a multi user brew environment, seems to be the least problematic solution I've come across so far.

1. Determine the path of the brew prefix, ie. the path that will be used to store files related to working with homebrew
2. Check that all users on the system who need access to `brew` are in the **admin** group
3. **Optional** Add a user to the admin group _if a user needs access to brew_
> Will require access / privileges to use the **sudo** command
4. Set the brew prefix path to be recursively owned by the **admin** group
5. Set the brew prefix path to be recursively writable by all users who are in the **admin** group
6. Verify the permissions of the brew prefix
7. brew 

---

### macOS

```shell
/usr/bin/env bash
echo $(brew --prefix)
echo $(groups whoami)
sudo dseditgroup -o edit -a $(whoami) -t user admin
sudo chgrp -R admin $(brew --prefix) 
sudo chmod -R g+rwX $(brew --prefix)
ls -lah $(brew --prefix)
```

> When working with a "multi-user" brew environment **user_a** can not remove / uninstall formula installed by **user_b**, ie. despite setting a umask for **user_a** and **user_b** the **Cellar** directory will not be group writeable and brew also uses lock files to prevent **user_b** from removing a formula isntalled by **user_a**.  That said, with the above setup, both users can install and remove their own formula and run programs installed from either user.

<a id="brew-tshoot-multi-user-env"></a>

### Troubleshooting multi user brew environment

Homebrew can create lock files in a `Locks` directory within the `brew --prefix` path.  These lock files are Formula_name.brewing and can be removed.  That said, make sure all users who use `brew` have read and write access to the `Locks` directory.

<a id="brew-working-with-python-2-3"></a>

## Working with Pythons - 2.x 3.x

<a id="brew-python-initial-setup"></a>

### Initial Setup

> After installing python via homebrew and is properly configured in the `PATH`

```shell
python -m pip install --upgrade setuptools
```

```shell
python -m pip install --upgrade pip
```

> ⚠️ When using the `--user` flag with `pip` on macOS packages, ie. `virtualenv` will be placed in `$HOME/Library/Python/[major.minor]/bin/

Homebrew can install concurrent Pythons on the local system.

Homebrew separates its pythons by creating separate binaries, ie.
python 2.x is located at

```shell
/usr/local/opt/python/libexec/bin/python
```

and python 3.x is located at

```shell
/usr/local/bin/python3
```

Both pythons use separate `pip` package managers to manage python dependencies, ie. python 2.x uses

```shell
/usr/local/opt/python/libexec/bin/pip
```

and python 3.x uses

```shell
/usr/local/bin/pip3
```

<a id="brew-python-useful-links"></a>

### Python Useful Links

[Homebrew documentation - Python](https://docs.brew.sh/Homebrew-and-Python.html)

<a id="brew-build-time-options"></a>

## Build time options / parameters

To show build time options for a homebrew formula

```shell
brew info [mr_fancy_pants_formula]
```

> brew info weechat

<a id="working-with-homebrew-casks"></a>

## Working with homebrew casks

To search for a brew formula from a cask, ie. `kodi`

```shell
brew search kodi
```

Output:

```shell
brew search kodi                                                                    0 < 14:24:28
==> Searching local taps...
==> Searching taps on GitHub...
caskroom/cask/kodi                                 caskroom/versions/kodi-development
==> Searching blacklisted, migrated and deleted formulae...
```

Then to install kodi

```shell
brew cask install kodi
```

To edit a formula, make sure the `$EDITOR` environment variable is set to your favorite text editor, ie. in the fish shell,

```shell
set -x EDITOR /path/to/your/favorite/editor
```

> `set -x` is fish shell specific, and will not with BASH

<strong>Ex</strong>

```shell
set -x EDITOR /home/linuxbrew/.linuxbrew/bin/nvim
```

Then one can edit the formula of choosing with the below command,

```shell
brew edit <name_of_formula.rb>
```

<strong>Ex</strong>

```shell
brew edit weechat.rb
```

To list all installed packages with homebrew 🍻

```shell
brew list
brew cask list
```

To get the SHA 256 hash of a file and put the hash in a clipboard on macOS

```shell
shasum -a 256 <name_of_file> | awk '{printf $1}' | pbcopy
```

<a id="homebrew-linuxbrew-working-with-formula"></a>

## Working with Homebrew or Linuxbrew formula

- [Instructions for modifying an existing 🍻 homebrew formula](https://github.com/Homebrew/brew/blob/master/docs/How-To-Open-a-Homebrew-Pull-Request.md#formulae-related-pull-request)
- [more instructions](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md#commit)

<a id="brew-useful-links"></a>

## Useful Links

- [Official - search for formula](http://formulae.brew.sh/)
- [How to Create and Maintain a Tap](https://github.com/Homebrew/brew/blob/master/docs/How-to-Create-and-Maintain-a-Tap.md)<br />
- [Formula Cookbook for developers](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md)<br />
- [Python for Formula Authors](https://github.com/Homebrew/brew/blob/master/docs/Python-for-Formula-Authors.md)<br />
- [A deep dive 🏊 into homebrew dependencies](http://blog.jpalardy.com/posts/untangling-your-homebrew-dependencies/)

<a id="brew-todos"></a>

## TODOs

- [x] ~~add entries to table of contents for this .md file~~
- [ ] figure out which binaries belong to which packages, ie. which package installed `locate`
