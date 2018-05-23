# Table of Contents
- [Universal IRC command](#universal-irc-commands)
- [Working with colors 🌈 in weechat](#working-with-colors-in-weechat)
- [Toggle time stamps in chat window](#timestamp-toggle)
- [Scripts](#scripts)
- [Save weechat session to disk](#save-restore-weechat-servers-channels-to-disk)
- [Weechat installation Notes using linuxbrew](#weechat-installation-notes)
- [Useful Links 🔗](#useful-links)
- [TODO](#todo)

<a href="universal-irc-commands"></a>

## Universal IRC commands

To search for a particular channel on a specific server

```irc
/msg alis LIST *searchterm*
```

To set IRC _realname_ setting

```irc
/set irc.server.freenode.realname “Chris”
```

> When changing the _realname_ setting you will have to disconnect / reconnect to the server for the change to percolate. 

<a href="working-with-colors-in-weechat"></a>

## Working with Colors 🌈 in WeeChat

To see what colors are supported within a weechat session

```irc
/color
```

A [good template](https://weechat.org/blog/tag/colors) for setting colors within weechat.

<a href="timestamp-toggle"></a>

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

To extend on the above **toggle timestamp** solution

```irc
/alias add toggle_time_2 /alias add tt /toggle_time\;/toggle_time_1
/alias add toggle_time_1 /alias add tt /toggle_time %H:%M:%S\;/toggle_time_2
```

Once the above aliases have been created, run

```irc
/toggle_time_2
```

Then bind <kbd>alt</kbd> + <kbd>t</kbd> to toggle timestamps.

```irc
key bind meta-t /tt
```

<a href="scripts"></a>

## Scripts

To get a list of the current loaded scripts within a weechat session

```irc
/script list
```

To permanently remove a script from starting up in future weechat sessions

```irc
/script remove [mr_fancy_pants_script]
```

To unload / remove a script from weechat

```irc
/script unload <name_of_script>
```
Example

```
/script unload shortenurl
```

To toggle the buffer list, ie. the list of channels within weechat.

```shell
/bar toggle buflist
```

>useful for when trying to read a description of a plugin for weechat.

<a name="save-restore-weechat-servers-channels-to-disk"></a>

## Save & restore weechat servers & channels to disk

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

To get weechat notification center support on macOS the below weechat script helps.
[weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)

> weechat will need to be built with python support.

If installing weechat via homebrew make sure to enable python 🐍 support

```shell
brew reinstall weechat --with-python
```

<a href="php-notes"></a>

## PHP notes

I installed php7.1 via homebrew following the steps outlined [here](https://developerjack.com/blog/2016/installing-php71-with-homebrew/)

Also make sure `/usr/local/sbin` is ahead of `/sbin` in `$PATH` which can be verified with

```shell
php --version
```

if not, I suggest editing the `/etc/paths` to reflect the proper ordering.

```shell
brew reinstall --with-httpd homebrew/php/php71
```

~~brew unlink httpd24~~ <= probably gunna want those in order to satisfy phplib requirements of weechat 🤔

`phplib7.so` is located in the below path

>/usr/local/Cellar/php71/7.1.12_23/libexec/apache2/libphp7.so

[Instructions for modifying an existing 🍻 homebrew formula](https://github.com/Homebrew/brew/blob/master/docs/How-To-Open-a-Homebrew-Pull-Request.md#formulae-related-pull-request)

[more instructions](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md#commit)

[🖕](https://gist.github.com/ipatch/fd4e36972e19c3e168c4db7267b760a2)

[Official - php.net - List of core configure options](http://php.net/manual/en/configure.about.php)

homebrew issue / question<br />
https://github.com/Homebrew/homebrew-php/issues/4557

<a name="weechat-installation-notes"></a>

## Weechat installation Notes using linuxbrew 

- make sure the linuxbrew implementation of `perl` is installed on the system and is properly configured in the `$PATH` ie. the linuxbrew verison `perl` is ahead of the system version of `perl` in the `$PATH`

> Weechat will compile from source using linuxbrew, however if linuxbrew perl is not installed, Weechat will compile from source however, the `perl` plugin will fail to load when trying to load from weechat. ¯\\_(ツ)_/¯

- To install weechat from source using linuxbrew run the below command

```shell
brew (re)install weechat --with-perl --with-python --with-ruby --build-from-source
```

If all goes well, weechat should load `perl` the next time it is started, and can tested by running the following command within weechat

```shell
/script install multiline.pl
```

<a href="useful-keybindings"></a>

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

<a name="useful-links"></a>

### Useful Links 🔗

- [Obtaining a cloak on freenode](https://freenode-feminism.github.io/cloak/)

- [Gist - Setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)
- [How to make multi line links clickable within weechat](https://weechat.org/blog/post/2014/02/16/Bare-display)<br />
- [How to find channels on freenode](https://freenode.net/kb/answer/findingchannels)<br />
- [Using Slack in your terminal with WeeChat](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/)
- [GitHub - weechat fork to get to compile](https://github.com/ipatch/homebrew-core/blob/fix-python-support-for-weechat-2.0.1/Formula/weechat.rb)
- [A Guide for Setting Up Weechat and Bitlbee](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/)

<a href="useful-links-notfications"></a>

#### Useful Links - Notifications

- [GitHub - weechat-pyrnotify](https://github.com/arnottcr/weechat-pyrnotify)
- [GitHub - weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)
- [Gist - setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)

<a name="todo"></a>

### TODOs

- [ ] move PHP notes to a different document
- [x] ~~figure out a way to toggle timestamps using the meta key + t then + s~~
- [ ] Review the following [link 🔗](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/) for setting up Bitlebee within weechat
- [ ] Review the following [link 🔗](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/) for setting up Slack chat within weechat
