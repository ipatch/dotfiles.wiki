# Contents

- [Working with Alacritty](#working-with-alacritty)
    - [Alacritty _Gotchas_](#alacritty-gotchas)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="working-with-alacritty"></a>

## Working with Alacritty

Alacritty does not provide any scrollback support out of the box, a useful work around is to use tmux.

Alacritty does not provide a way to create a new window.

<a href="alacritty-gotchas"></a>

### Alacritty _Gotchas_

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
- [alacritty _install & setup_](https://arslan.io/2018/02/05/gpu-accelerated-terminal-alacritty/)

<a href="useful-links-dotfiles-wiki"></a>

### Useful Links _dotfiles wiki_

- [Hyper Notes](Hyper-term-Notes)
- [iTerm2 Notes](iTerm2-Notes)
- [tmux Notes](tmux-Notes)

<a href="todos"></a>

## TODOs
