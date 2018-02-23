# Table of Contents
1. [Save weechat session to disk](#save-weechat-session)
2. [Weechat installation Notes using linuxbrew](#weechat-installation-notes)
3. [Useful Links 🔗](#useful-links)
4. [TODO](#todo)
5. [Toggle time stamps in chat window](#timestamp-toggle)

## Toggle timestamps
To toggle timestamps see 👉 [click me](https://github.com/weechat/weechat/wiki/Triggers#toggle-time-display-on-buffer-like-toggle_timepy)

**TL;DR;DC**

On Weechat >= 1.8

```irc
/trigger add cmd_toggle_time command toggle_time
/trigger set cmd_toggle_time regex ""
/trigger set cmd_toggle_time command /mute /set weechat.look.buffer_time_format "${if:${weechat.look.buffer_time_format}==?${tg_argv1}:}"
```

To hide the timestamps with the newly created trigger
```irc
/toggle_time
```
 
 To show the timestaps
 ```irc
/toggle_time %H:%M:%S
 ```

## Scripts
To get a list of the current loaded scripts within a weechat session
```irc
/script list
```
To permanently remove a script from starting up in future weechat sessions
```irc
/script remove [mr_fancy_pants_script]
```

TL;DR

weechat python support does not require PHP at all, explicitly turned off support for PHP in local fork of weechat.

also python support will not compile using homebrew properly if multiple pythons are in the PATH.

---

To search for a particular channel on a specific server
```irc
/msg alis LIST *searchterm*
```


To toggle the buffer list, ie. the list of channels within weechat.
```shell
/bar toggle buflist
```
>useful for when trying to read a description of a plugin for weechat.

---
### Save weechat session to disk <a name="save-weechat-session"></a>
To auto-join a channel on the freenode server when starting weechat.
```diff
- /set irc.server.freenode.autojoin "#channel1,#channel2"
+ /script
```
* Find `autojoin.py` and press <kbd>i</kbd> then <kbd>enter</kbd> to install.
```shell
/autojoin --run
/layout store
/save
```
Credit [💳](https://superuser.com/a/743217/148584)

---

To get weechat notification center support on macOS the below weechat script helps.
[weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)
> weechat will need to be built with python support.
If installing weechat via homebrew make sure to enable python 🐍 support
```shell
brew reinstall weechat --with-python
```

Going down the [🐇 🕳](https://gist.github.com/ipatch/e4c272395b3bea87a93779da1908dc95)<br />
<br />
For reasons I don't know or really care to know for the time being `cmake` needs php >= 7.0 in order to build weechat with python support ¯\\_(ツ)_/¯<br />
<br />
I installed php7.1 via homebrew following the steps outlined [here](https://developerjack.com/blog/2016/installing-php71-with-homebrew/)

Also make sure `/usr/local/sbin` is ahead of `/sbin` in $PATH which can be verified with
```shell
php --version
```

if not, I suggest editing the `/etc/paths` to reflect the proper ordering.

```shell
brew reinstall --with-httpd homebrew/php/php71
```
~~brew unlink httpd24~~ <= probably gunna want those in order to satisfy phplib requirements of weechat 🤔

phplib7.so is located in the below path
>/usr/local/Cellar/php71/7.1.12_23/libexec/apache2/libphp7.so

<hr>

[Instructions for modifying an existing 🍻 homebrew formula](https://github.com/Homebrew/brew/blob/master/docs/How-To-Open-a-Homebrew-Pull-Request.md#formulae-related-pull-request)

[more instructions](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md#commit)

[🖕](https://gist.github.com/ipatch/fd4e36972e19c3e168c4db7267b760a2)


Working with other people's git repositories.<br />
https://help.github.com/articles/configuring-a-remote-for-a-fork/


PHP 💩<br />
http://php.net/manual/en/configure.about.php

homebrew issue / question<br />
https://github.com/Homebrew/homebrew-php/issues/4557

---
### Weechat installation Notes using linuxbrew <a name="weechat-installation-notes"></a>
* make sure the linuxbrew implementation of `perl` is installed on the system and is properly configured in the `$PATH` ie. the linuxbrew verison `perl` is ahead of the system version of `perl` in the `$PATH`
> Weechat will compile from source using linuxbrew, however if linuxbrew perl is not installed, Weechat will compile from source however, the `perl` plugin will fail to load when trying to load from weechat. ¯\\_(ツ)_/¯
* To install weechat from source using linuxbrew run the below command
```shell
brew (re)install weechat --with-perl --with-python --with-ruby --build-from-source
```
If all goes well, weechat should load `perl` the next time it is started.
<br />
One can test by running the following command within weechat
```shell
/script install multiline.pl
```
---

To set IRC _realname_ setting
```irc
/set irc.server.freenode.realname “Chris”
```
> When changing the _realname_ setting you will have to disconnect / reconnect to the server for the change to percolate. 

---

To show loaded scripts
```irc
/script list
```
To unload / remove a script from weechat
```irc
/script unload <name_of_script>
```
Example
```
/script unload shortenurl
```

---
## Useful keybindings / macros
To toggle the nick list in weechat with a sane key binding
```irc
/key bind meta-n /bar toggle nicklist
```
To toggle the buffer list in weechat with a sane key binding
```irc
/key bind meta-b /bar toggle buflist
```
> The meta key is the <kbd>option</kbd> / <kbd>alt</kbd>

### Useful Links 🔗 <a name="useful-links"></a>
* [Gist - Setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)
* [How to make multi line links clickable within weechat](https://weechat.org/blog/post/2014/02/16/Bare-display)<br />
* [How to find channels on freenode](https://freenode.net/kb/answer/findingchannels)<br />
* [Using Slack in your terminal with WeeChat](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/)
* [GitHub - weechat fork to get to compile](https://github.com/ipatch/homebrew-core/blob/fix-python-support-for-weechat-2.0.1/Formula/weechat.rb)
* [A Guide for Setting Up Weechat and Bitlbee](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/)
#### Useful Links - Notifications
* [GitHub - weechat-pyrnotify](https://github.com/arnottcr/weechat-pyrnotify)
* [GitHub - weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)
* [Gist - setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)

---

### TODO <a name="todo"></a>
- [ ] figure out a way to toggle timestamps using the meta key + t then + s
- [ ] Review the following [link 🔗](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/) for setting up Bitlebee within weechat
- [ ] Review the following [link 🔗](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/) for setting up Slack chat within weechat
