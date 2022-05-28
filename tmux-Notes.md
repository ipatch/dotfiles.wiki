<a id="contents"></a>

## Contents

- [Gotchas](#gotchas)
  - [truecolor support](#truecolor-support)
  - [Italic font support](#gotchas-italic-font-support")
- [General Notes](#general-notes)
  - [Troubleshooting Custom Term Entries](#tshoot-custom-term-entries)
- [General tmux Usage](#general-tmux-usage)
  - [Working with Sessions](#working-with-sessions)
  - [Working with Windows](#working-with-windows)
  - [Working with Panes](#working-with-panes)
- [Plugins](#plugins)
- [Pair Programming with tmux](#pair-programming-with-tmux)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="gotchas"></a>

## Gotchas

<a id="truecolor-support"></a>

### Gotchas Truecolor support

> 🚨  Getting truecolor _24 bit_ color support working in tmux is a total pain in the ass.  The tmux server **MUST** be restarted when adjusting the below settings.  Reloading the configuration is not enough!

Add the below lines to the `tmux.conf` file to get truecolor working. 🤞

```conf
set -g default-terminal "xterm-256color"
set-option -ga terminal-overrides ",xterm-256color:Tc"
```

> Neovim will whine 😭 about the terminal being explicitly set to **xterm-256color**   `screen256-color` handles italic font a little better within tmux as opposed to using `xterm-256color` but truecolor support is lost when setting tmux `TERM` to `screen256-color` within tmux.

<a id="gotchas-italic-font-support"></a>

### Gotchas Italic font support

To get _italic_ font working within tmux, [click here](https://medium.com/@dubistkomisch/how-to-actually-get-italics-and-true-colour-to-work-in-iterm-tmux-vim-9ebe55ebc2be)

> The terminal emulator _iTerm_ _etc_ must be able to support italic font.

To add an italic terminfo entry for a particular user

```shell
mkdir ~/.terminfo
```

Create `xterm-256color-italic.terminfo` and put the below contents within it or paste the contents from the system clipboard into the file.

```conf
xterm-256color-italic|xterm with 256 colors and italic,
  sitm=\E[3m, ritm=\E[23m,
  use=xterm-256color,
```

or

```shell
pbpaste > /path/to/xterm-256color-italic.terminfo
```

Then create a `tmux-256color-italic.terminfo` file and put the below contents within it or paste the contents from the system clipboard into the file.

```conf
tmux-256color|tmux with 256 colors,
  ritm=\E[23m, rmso=\E[27m, sitm=\E[3m, smso=\E[7m, Ms@,
  khome=\E[1~, kend=\E[4~,
  use=xterm-256color, use=screen-256color,
```

```shell
pbpaste > $dots/terms/tmux/tmux-256color.terminfo
```

To install the newly created **terminfo** entries for this particular user.

```shell
tic -x -o ~/.terminfo $dots/terms/tmux/xterm-256color-italic.terminfo
tic -x -o ~/.terminfo $dots/terms/tmux/tmux-256color.terminfo
```

<strong>tmux.conf</strong>

```conf
set -g default-terminal 'tmux-256color'
set -as terminal-overrides ',xterm*:Tc'
```

And finally for the icing on the 🎂

<strong>.vimrc</strong>

```vim
highlight Comment gui=italic
let &t_8f="\<Esc>[38;2;%lu;%lu;%lum"
let &t_8b="\<Esc>[48;2;%lu;%lu;%lum"
set termguicolors
```

<a id="general-notes"></a>

## General Notes

- [**github** recording a asciicast / ascienma within tmux](https://github.com/asciinema/asciinema/wiki/Recording-tmux-session)

### tmux / General Notes / fresh install

###### tags, #tmux #mouse #enable

If working with tmux on a system where tmux has just been installed and getting mouse support going before setting up a **$HOME/.tmux.conf** then run the below command

```shell
:set -g mouse on
```

To manually reload a tmux configuration file, ie. `~/.tmux.conf`

<kbd>prefix + :</kbd>

```tmux
:source-file ~/.tmux.conf
```

> The above command is useful when there is not key binding set for reloading a tmux configuration file.

<a id="tshooting-custom-term-entries"></a>

### Troubleshooting Custom term entries

When using `tic` to install custom term entries to get 24 bit **truecolor** support along with italics working a Linux box, and within tmux the below settings may need to be set.

> When opening a `ncurses` based application, ie. `mutt` on a Linux box the below error will more than likely be presented when trying to launch mutt.

```shell
Error opening terminal: xterm-256color-italic
```

To resolve the above error message, make sure `ncurses-term` has been installed along with `xterm`, and then set `TERM` to `xterm` in a shell configuration file, ie. `config.fish`.  For reasons I don't understand setting `TERM` to `xterm` allows `mutt` to properly launch within iTerm.app through an ssh session to a Debian box. ¯\\_(ツ)_/¯

> tmux is short for terminal multiplexer

- By default all tmux key bindings will require a **_prefix_** key sequence before they are active.  The **_prefix_** is initially set as <kbd>control</kbd>+<kbd>b</kbd>

- tmux can be used for a  paired programming session, ie. two people can login to the same tmux session and edit the same files.

<a id="general-tmux-usage"></a>

## General tmux Usage

To start a new tmux session with a particular name

```shell
tmux new-session -s [session_name]
```

or

```shell
tmux new -s [session-name]
```

###### tags, #create #background #session #tmux #new

💡 To create a new tmux session in a **detached** state

```shell
tmux new -s [session-name] -d
```

To list all the tmux commands

```shell
tmux list-commands
```

To list all the current key-bindings

```shell
tmux list-keys
```

To print a list of global options being set in tmux

<kbd>prefix</kbd> + <kbd>:</kbd> `show-options -g`

To list available tmux sessions

```shell
tmux list-sessions
```

or

```shell
tmux ls
```

To display a list of sessions known to the local box

> The below key-binding works by pressing the **prefix** key combo, then pressing <kbd>s</kbd>

<kbd>prefix</kbd> + <kbd>s</kbd>

To attach to a tmux session using its name

```shell
tmux attach -t [session-name]
```

To kill a tmux session using its name

```shell
tmux kill-session -t [session-name]
```

To cycle through various pane layouts in tmux

> _prefix_ refers to pressing **control** + _whatever key you have assigned_ ie. in my situation it would be <kbd>control</kbd> + <kbd>s</kbd>

<kbd>prefix</kbd> then <kbd>spacebar</kbd>

To detach from a tmux session

<kbd>prefix</kbd> + <kbd>d</kbd>

To get a list of all keybindings and associated commands that trigger these bindings

<kbd>prefix</kbd> + <kbd>?</kbd>

> When using the `-r` flag in conjunction with the `bind` keyword in the `.tmux.conf` file it allows one to repeat a command without having to repeatedly input the <kbd>prefix</kbd>

To get scroll back history when using tmux with iTerm2, see [💳](https://stackoverflow.com/a/37879399/708807)

To clear scroll back history for a tmux pane

> Get into tmux **command mode**

<kbd>prefix + :</kbd>

```tmux
:clear-history
```

<a href="working-with-windows"></a>

### Working with Windows

To move _grab_ a window from a separate session into the current session [learn more][lm1]

```
move-window -s $session_name:$window_index # move window from session into current active session
```

[lm1]: <https://stackoverflow.com/a/48478257/708807>

To quickly **jump** between the previous and next window regardless of the window location within a session.

<kbd>prefix</kbd>+<kbd>L</kbd>

> This will **NOT** jump between windows within the same session, but rather jump between previous and current window from the current and previous session.

To rename a tmux window

<kbd>prefix</kbd>+<kbd>,</kbd>

To move the current window to alternate position, ie. move window 10 to window 1 in the index of tmux windows

1. Enter into tmux command mode

<kbd>prefix</kbd>+<kbd>:</kbd>

2. Enter the below command

```shell
swap-window -t 1
```

> The above command will move the current window to the right one position, and if the current window is the last window in the index of windows, then it will move it to window 1 within the index, and move all other windows accordingly.

To move the current window to the left by 1

```shell
:swap-window -t -1
```

<a id="working-with-sessions"></a>

### Working with Sessions

To print a graphical list of available tmux sessions

<kbd>prefix</kbd> + <kbd>s</kbd>

To move the active window to a different session

```shell
:move-window -t [OTHER_SESSION]:
```

To move a different window from the same session to an alternate session

```shell
:move-window -s [CURRENT_SESSION]:[WINDOW] -t [OTHER_SESSION]
```

<a id="working-with-panes"></a>


### Working with Panes

To move a pane within a tmux window to the right, [learn more](https://stackoverflow.com/a/46540876/708807)

<kbd>prefix</kbd> + <kbd>}</kbd>

To maximize a pane within a tmux window

<kbd>prefix</kbd> + <kbd>z</kbd>

To restore the pane to the previous size

<kbd>prefix</kbd> + <kbd>z</kbd>

To kill a pane within a window

<kbd>prefix</kbd> + <kbd>x</kbd>

To create a vertical split from the current pane

<kbd>prefix</kbd> + <kbd>%</kbd>

To create a horizontal split from the current pane

<kbd>prefix</kbd> + <kbd>"</kbd>

To break the current pane within a window into it's own window

<kbd>prefix</kbd> + <kbd>!</kbd>

> ❗️ A **single** pane can **NOT** be broken into it's own window if it is the only pane within it's current window.

To bring the _broken pane_ into the curent window use the below command syntax

```shell
:join-pane [session:window:pane]
```

<a id="plugins"></a>

## Plugins

To manage tmux plugins check out [tpm](https://github.com/tmux-plugins/tpm)

To manage sessions, windows, panes (including pane layouts), [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)

<a id="pair-programming-with-tmux"></a>

## Pair Programmming with tmux

1. The first user on the system can start a tmux session

```shell
tmux new-session -s apples-and-oranges
```

2. The second user on the system can connect to the existing session

```shell
tmux new-session -t apples-and-oranges -s user2session
```


## Useful Links 🔗

<a name="useful-links"></a>

- [http://tmuxcheatsheet.com][ul1]
- [How to fix mouse breakage in tmux](https://gist.github.com/subfuzion/814b3360e9f0b2d89c08)
- [hackernoon.com - Gentle Intro to tmux](https://codeburst.io/all-about-node-js-you-wanted-to-know-25f3374e0be7)


[ul1]: <http://tmuxcheatsheet.com>

<a id="todos"></a>

## TODOs

- [ ] QUESTION > is it possible to run the same key binding in all panes within a tmux window?
- [ ] REVIEW > [**se** > tmux > complete list of flags](https://unix.stackexchange.com/a/184255/33002)
- [ ] Read the following [article](https://medium.freecodecamp.org/tmux-in-practice-integration-with-system-clipboard-bcd72c62ff7b) about using shared clipboard to solve issues with cross system copy / paste.
- [x] ~~figure out starting a interactive fish shell session within tmux, the `$fish_users_paths` are duplicating.~~
