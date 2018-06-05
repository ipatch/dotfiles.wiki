## Contents
- [Working with iTerm2](#working-with-iterm2)
	- [iTerm2 **Gotchas**](#iterm2-gotchas)
- [Working with Alacritty](#working-with-alacritty)
    - [Alacritty **Gotchas**](#alacritty-gotchas)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="working-with-iterm2"></a>

## Working with iTerm2

<a href="iterm2-gotchas"></a>

## iTerm2 **Gotchas**

When messing around with locale settings make sure,

> As of June 4, 2018, I no longer have **Set local variables automatically** checked for my iTerm2 profiles.
 [x] Set locale variables automatically

is set, within the `Terminal` under the `Profiles` tab.

If the above setting isn't set within iTerm2 locale settings have been know to get jacked. 🏋️‍♀️

<a href="useful-links"></a>

## Useful Links

- Cursor color tricks, see [🙈](http://ass.kameli.org/cursor_tricks.html)

<a href="todos"></a>

## TODOs


<a href="working-with-alacritty"></a>

## Working with Alacritty

Alacritty does not provide any scrollback support out of the box, a useful work around is to use tmux.

Alacritty does not provide a way to create a new window.

<a href="alacritty-gotchas"></a>

### Alacritty **Gotchas**

If the correct font is not properly set within the `alacritty.yml` file within the `$XDG_CONFIG_HOME` Alacritty will fail to launch.

To use a font family with spaces in the name, ie. **IBM Plex** make sure to quote the name of the font family, ie. `"IBM Plex"`

To list and search for a particular font on macOS

```fish
fc-match -a | grep -i "[mr-fancy-search-string-within-font-family-name]"
```

> The font family name is listed with double quotes when outputted to STDOUT with the above command.

<a href="useful-links"></a>

## Useful Links
- [iTerm2](https://iterm2.com/)
- [kitty](https://github.com/kovidgoyal/kitty)
- [alacritty](https://github.com/jwilm/alacritty)
- [alacritty **install & setup**](https://arslan.io/2018/02/05/gpu-accelerated-terminal-alacritty/)

<a href="useful-links-dotfiles-wiki"></a>

### Useful Links **dotfiles wiki**
- [iTerm2 Notes](iTerm2-Notes)
- [tmux Notes](tmux-Notes)

<a href="todos"></a>

## TODOs
