## Contents

<a id="contents"></a>

- [Working with iTerm2](#working-with-iterm2)
  - [iTerm2 **Gotchas**](#iterm2-gotchas)
  - [iTerm2 **Useful Links**](#iterm2-useful-links)
- [Working with Hyper](#working-with-hyper)
  - [Hyper **Useful Links**](#hyper-useful-links)
- [Working with Alacritty](#working-with-alacritty)
  - [Alacritty **Gotchas**](#alacritty-gotchas)
- [Useful Links](#useful-links)
- [TODOs](#todos)

## Working with iTerm2

<a id="working-with-iterm2"></a>

### iTerm2 Gotchas

<a id="iterm2-gotchas"></a>

When messing around with locale settings make sure,

- [x] Set locale variables automatically

is set, within the `Terminal` under the `Profiles` tab.

If the above setting isn't set within iTerm2 locale settings have been know to get jacked. 🏋️‍♀️

> Both **iTerm2** and **Terminal.app** get their locale settings from `AppleLocale`

The `AppleLocale` setting can be statused with

```shell
defaults read -g AppleLocale
```

<a id="iterm2-useful-links"></a>

### iTerm2 Useful Links

- Cursor color tricks, see [🙈](http://ass.kameli.org/cursor_tricks.html)

<a id="iterm2-todos"></a>

## Working with Hyper

<a id="hyper-useful-links"></a>

### Hyper Useful Links

- [**GitHub** | An awesome 👌 guide to setting up hyper](https://github.com/bnb/awesome-hyper)

<a id="working-with-alacritty"></a>

## Working with Alacritty

### i need emojis, ...what i can say

i spent the afternoon brushing up some git skillz, just so i could finally insert an emoji #forfuckssake using alacritty. long story short, somebody had already got the emoji input menu working on macos (god bless your soul & your time).

https://github.com/alacritty/alacritty/pull/3561

that pr was never merged into the upstream master branch of alacritty (WHATTTTEVERRR).

there have been several open issues about getting the emoji/input pickers going with alacritty but none have been implemented upstream. decided to rebase the PR ontop of the current git master so i can insert emojis in alacritty and when i type markdown docs using neovim yay 🙌.

- https://github.com/alacritty/alacritty/issues/1895 **(Can't bring up input menu)**
- https://github.com/alacritty/alacritty/issues/3245 **(Missing native menu items on macOS)**

- [**github** alacritty color schemes][ul1]

[ul1]: <https://github.com/alacritty/alacritty/wiki/Color-schemes>

Working with different font sizes within Alacritty.  The font size within a terminal can be adjusted using <kbd>meta +</kbd> or <kbd>meta -</kbd>.  Keep in mind the actual font size or adjusted font size can not be printed to the terminal or read from the active terminal session.  A possible work around is to open another terminal with the below command

```shell
alacritty -v
```

Then adjust the font size similiar to the previous terminal, and look for the font size printed to STDOUT, and then divide that font size by 2.

### Upgrading Alacritty on macOS

To update Alacritty on macOS there are **two** binaries that need to be updated.

1. To update **Alacritty.app**

```shell
cd /path/to/alacritty/git/src
git pull upstream master
git push origin master
make app
cp -r target/release/osx/Alacritty.app /Applications
```

To update **/usr/local/bin/alacritty**

```shell
cargo install --git https://github.com/jwilm/alacritty
```

To update the completions for fish shell

```shell
cd /path/to/alacritty/git/src
cp -r alacritty-completions.fish $__fish_datadir/vendor_completions.d/alacritty.fish
```

Alacritty does not provide any scrollback support out of the box, a useful work around is to use tmux.

Alacritty does not provide a way to create a new window.

If a connection to a remote server is broken due to network loss, ie. a SSH session is terminated unexpectedly, the hung SSH session can be terminated gracefully with,
<kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>.</kbd>

> However running the above key sequence could render the terminal unusable due to mouse clicks not properly being sent to the terminal emulator, thus try reseting the terminal

![alacritty-broken-pipe-mouse-click](https://i.imgur.com/KPzRwnj.png)

```shell
reset
```

To update Alacritty using **cargo**

```shell
cargo install --git https://github.com/jwilm/alacritty
```

<a id="alacritty-key-bindings"></a>

### Alacritty Key Bindings

To setup a _meta_ key binding, ie. <kbd>alt</kbd> + <kbd>[ALPHA_KEY]</kbd>, as far as I can tell, any of the alpha keys on the keyboard can be used, i.e **A** through **z**.  All that is required is to do something like,

<strong>alacritty.yml</strong>

```conf
key_bindings:
- { key: [ALPHA_KEY],        mods: Alt,     chars: "\x1b[ALPHA_KEY]"                       }
```

> Substitute `[ALPHA_KEY]` with a key of **A** through **z** on the keyboard.

<strong>Ex</strong>

```conf
key_bindings:
- { key: Q,        mods: Alt,     chars: "\x1bq"                       }
```

The example above adds a keybinding for <kbd>alt</kbd> + <kbd>q</kbd>

<a id="alacritty-gotchas"></a>

### Alacritty Gotchas

If the correct font is not properly set in the **alacritty.yml** file within the **$XDG_CONFIG_HOME** Alacritty will fail to launch.

To use a font family with spaces in the name, ie. **IBM Plex** make sure to quote the name of the font family, ie. `"IBM Plex"`

To list and search for a particular font on macOS

```shell
fc-match -a | grep -i "[mr-fancy-search-string-within-font-family-name]"
```

> The font family name is listed with double quotes when outputted to STDOUT with the above command.

<a id="alacritty-determine-current-size-of-window"></a>

### Alacritty > determine current size of window

```shell
alacritty -v
```

After alacritty has been launched certain outputs can determine the current window / PTY size of the window on macOS.

- Width & Height
- Cell Size

Divide the **width** by the first listed **Cell Size** and that is the ~ PTY dimension of **Column**

<a id="useful-links"></a>

## Useful Links

- [iTerm2](https://iterm2.com/)
- [kitty](https://github.com/kovidgoyal/kitty)
- [alacritty](https://github.com/jwilm/alacritty)
- [alacritty **install & setup**](https://arslan.io/2018/02/05/gpu-accelerated-terminal-alacritty/)

<a id="useful-links-dotfiles-wiki"></a>

### Useful Links _my dotfiles wiki_

- [tmux Notes](tmux-Notes)

<a id="todos"></a>

## TODOs

- [ ] _time permitting_ do some research on auto resizing termnial windows based on the width of the output
