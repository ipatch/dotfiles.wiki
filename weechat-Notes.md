<a id="contents"></a>

## Contents

- [Universal IRC command](#universal-irc-commands)
- [Customizing weechat setup](#customizing-weechat-setup)
- [Enable SSL with weechat](#enable-ssl-with-weechat)
  - [Set autoconnect and auth with nickserv](#set-autoconnect-and-auth-with-nickserv)
- [Working with colors 🌈 in weechat](#working-with-colors-in-weechat)
- [Toggle time stamps in chat window](#timestamp-toggle)
- [Scripts](#scripts)
- [**Save & restore weechat servers & channels to disk**](#save-restore-weechat-servers-channels-to-disk)
  - [Updating weechat settings that have been encrypted with git-crypt](#updating-weechat-settings-that-have-been-encrypted-with-git-crypt)
    - [TODO](#weechat-git-crypt-update-todo)
- [Weechat installation Notes using linuxbrew](#weechat-installation-notes)
- [Save weechat session to disk](#save-restore-weechat-servers-channels-to-disk)
- [Weechat installation Notes using linuxbrew](#weechat-installation-notes)
- [Useful keybindings / macros](#useful-keybindings)
- [Useful Links 🔗](#useful-links)
- [TODO](#todo)


## Universal IRC commands

<a id="universal-irc-commands"></a>

To search for a particular channel on a specific server

```irc
/msg alis LIST *searchterm*
```

To set IRC _realname_ setting

```irc
/set irc.server.freenode.realname “Chris”
```

> When changing the _realname_ setting you will have to disconnect / reconnect to the server for the change to percolate.

<a id="customizing-weechat-setup"></a>

## Customizing weechat setup

<a id="enable-ssl-with-weechat"></a>

### Enable SSL with weechat

<strong>Ex</strong>

```irc
/set irc.server.freenode.ssl on
/set irc.server.freenode.ssl_verify on
/set irc.server_default.sasl_mechanism dh-blowfish
/set irc.server.freenode.sasl_username "mr-fancy-username"
/set irc.server.freenode.sasl_password "mr-fancy-password"
```

<a id="set-autoconnect-and-auth-with-nickserv"></a>

### Set autoconnect and authenticate with nickserver

<strong>Ex</strong>

```diff
/set irc.server.freenode.autoconnect on
- /set irc.server.freenode.command '/msg NickServ identify "mr-fancy-password"
/set irc.server freenode.command "/msg nickserv identify ${sec.data.freenode}"
```

<a id="working-with-colors-in-weechat"></a>

## Working with Colors 🌈 in WeeChat

To see what colors are supported within a weechat session

```irc
/color
```

A [good template](https://weechat.org/blog/tag/colors) for setting colors within weechat.

<a id="timestamp-toggle"></a>

## Toggle timestamps

To toggle timestamps see 👉 [click me](https://github.com/weechat/weechat/wiki/Triggers#toggle-time-display-on-buffer-like-toggle_timepy)

<strong>TL;DR;DC</strong>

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

To show the timestamps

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

<a id="scripts"></a>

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
/script unload [name_of_script]
```

Example

```irc
/script unload shortenurl
```

To toggle the buffer list, ie. the list of channels within weechat.

```shell
/bar toggle buflist
```

> useful for when trying to read a description of a plugin for weechat.

### Scripts / Useful Links

[**weechat.org** > user guide > scripts](https://weechat.org/files/doc/stable/weechat_user.en.html#scripts_plugins)


## Save & restore weechat servers & channels to disk

<a id="save-restore-weechat-servers-channels-to-disk"></a>

To auto-join a channel on the freenode server when starting weechat.

```diff
- /set irc.server.freenode.autojoin "#channel1,#channel2"
+ /script
```

- Find `autojoin.py` and press <kbd>i</kbd> then <kbd>enter</kbd> to install.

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

### Updating weechat settings that have been encrypted with git-crypt

<a id="updating-weechat-settings-that-have-been-encrypted-with-git-crypt"></a>

- make sure git repo is in an unlocked state

```shell
git-crypt unlock
```

> Verify files have been unlocked by opening them in a  text editor

<details>
<summary>Update weechat settings</summary>

```shell
/autojoin --run
/layout store
/save
```

</details>

<details>
<summary>Copy updated weechat settings to their corresponding encrypted file name.</summary>

```shell
for f in irc.conf sec.conf weechat.conf plugins.conf
  cp -iv $f $f.shu
end
```

</details>

<details>
<summary>Add, commit, then lock the changes</summary>

```shell
git add .
git commit -m "weechat setting updates"
git-crypt lock
```

</details>

<details>
<summary>git push changes to remote repo</summary>

```shell
git push
```

</details>

<a id="weechat-git-crypt-update-todo"></a>

#### TODO

- [ ] construct a more streamlined workflow for updating files that have been encrypted using **git-crypt**

<a id="weechat-installation-notes"></a>

## Weechat installation Notes using linuxbrew

- make sure the linuxbrew implementation of `perl` is installed on the system and is properly configured in the `$PATH` ie. the linuxbrew version `perl` is ahead of the system version of `perl` in the `$PATH`

> Weechat will compile from source using linuxbrew, however if linuxbrew perl is not installed, Weechat will compile from source however, the `perl` plugin will fail to load when trying to load from weechat. ¯\\_(ツ)_/¯

- To install weechat from source using linuxbrew run the below command

```shell
brew (re)install weechat --with-perl --with-python --with-ruby --build-from-source
```

If all goes well, weechat should load `perl` the next time it is started, and can tested by running the following command within weechat

```shell
/script install multiline.pl
```

## Useful keybindings / macros

<a id="useful-keybindings"></a>

To toggle the nick list in weechat with a sane key binding

```irc
/key bind meta-n /bar toggle nicklist
```

To toggle the buffer list in weechat with a sane key binding

```irc
/key bind meta-b /bar toggle buflist
```

> The meta key is the <kbd>option</kbd> / <kbd>alt</kbd>


## Useful Links 🔗

<a id="useful-links"></a>

- [Obtaining a cloak on freenode](https://freenode-feminism.github.io/cloak/)
- [Gist - Setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)
- [How to make multi line links clickable within weechat](https://weechat.org/blog/post/2014/02/16/Bare-display)<br />
- [How to find channels on freenode](https://freenode.net/kb/answer/findingchannels)<br />
- [Using Slack in your terminal with WeeChat](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/)
- [GitHub - weechat fork to get to compile](https://github.com/ipatch/homebrew-core/blob/fix-python-support-for-weechat-2.0.1/Formula/weechat.rb)
- [A Guide for Setting Up Weechat and Bitlbee](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/)

### Useful Links - Notifications

<a id="useful-links-notifications"></a>

- [**GitHub** weechat-pyrnotify](https://github.com/arnottcr/weechat-pyrnotify)
- [**GitHub** weechat-notification-center](https://github.com/sindresorhus/weechat-notification-center)
- [**Gist** setting up WeeChat colors](https://gist.github.com/zer4tul/80bf7a8783b14cc10449)
- [**blog** FiXato's guide to WeeChat](https://guides.fixato.org/weechat/)
- [**wiki.archlinux.org** WeeChat](https://wiki.archlinux.org/index.php/WeeChat)

<a id="todo"></a>

### TODOs

- [x] ~~figure out a way to toggle timestamps using the meta key + t then + s~~
- [ ] Review the following [link 🔗](https://zanshin.net/2015/01/10/a-guide-for-setting-up-weechat-and-bitlbee/) for setting up Bitlebee within weechat
- [x] ~~Review the following [link 🔗](https://blog.bennycornelissen.nl/post/using-slack-in-your-terminal-with-weechat/) for setting up Slack chat within weechat~~
