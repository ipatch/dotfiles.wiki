# Table of Contents
- [General Usage](#general-usage)
- [Working with jobs](#working-with-jobs)
    - [Moving a jobs to and from foreground to background](#moving-jobs-fg-bg)
- [Working with PATHs](#working-with-paths)
- [Working with aliases](#working-with-aliases)
- [Random Hacky shit](#random-hacky-shit)
- [Working with Functions](#working-with-functions)
- [fzf](#fzf)
- [BASH Notes](#bash-notes)
- [Useful Links](#useful-links)
- [TODOs](#todos)


<a href="general-usage"></a>

## General Usage

To create four new files using _**brace**_ expansion

```fish
touch {macOS,windows,linux,freebsd}
```

To display the know <kbd>tab</kbd> completions for a command within fish shell.

```shell
fish_update_completions
```

> `fish_update_completions` should be run periodically ie. with a cron job to stay current with completions.

then to display a list of completions for a command, ie.

```shell
<command> -
```
> the <kbd>tab</kbd> key must be pressed after inserting the <kbd>-</kbd> to display a list of completions.

To reload the fish shell environment without closing the current shell session, ie. closing a tab / window in iTerm.

> The below command is useful when editing files such as `config.fish` and want to see the changes applied in the current session.

```fish
exec fish
```

<details>
<summary>Screenshot 📸 <a href="http://fishshell.com/assets/img/screenshots/man_completions.png">💳</a></summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/fish-tab-completions.png" alt="fish-shell-command-completions">
</details>
<br />

<a href="working-with-jobs"></a>

## Working with jobs

<a href="moving-jobs-fg-bg"></a>

### Moving a job / process from foreground and running it in the background
1. If a job is running the foreground of an interactive shell, thus not allowing
the user to interact with the shell, the process can be suspended with
<kbd>control</kbd>+<kbd>z</kbd>
2. Then the process can be moved to the _background_ with `bg` command.
> The above `bg` command will unsuspend the process and resume its operation.
3. To keep the process running after the interactive shell session has been
   exited from, run `disown`
> If the process is running the background and needs to be moved to the foreground of an interactive shell session use the `fg` command.

<a href="working-with-paths"></a>

### Working with PATHs

To display a list of PATHs on the system

```shell
pretty-path
```

To erase a path from the outputted list

```
set -e PATH[<the_number_of_the_path_entry_to_delete>]
```

Example
```
set -e PATH[3]
```
Credit [💳](https://github.com/fish-shell/fish-shell/issues/2639#issuecomment-301896209)

<a href="working-with-aliases"></a>

### Working with aliases
To print a list of aliases for the current fish session
```fish
alias
```
To remove an alias [💳](https://stackoverflow.com/a/22538401/708807)
```fish
functions -e <name_of_alias>
```
Example,
```fish
functions -e less
```

<a href="random-hacky-shit"></a>

### Random hacky shit
Created the below alias on both *nix and macOS to allow tmux to find fish stored
in a centeral location.
```fish
ln -sf (which fish) /bin/fish
```

<a href="working-with-functions"></a>

## Working with Functions

To print the description for a custom function

```fish
functions --details -v <name_of_custom_function>
```
Example
```fish
╭─capin at rogue in /opt/Code/dotfiles (master ✔)
╰─λ functions --details -v toggle_homebrew_python_path                                121 < 14:18:21
/Users/capin/.config/fish/functions/toggle_homebrew_python_path.fish
autoloaded
1
scope-shadowing
toggle homebrew python 🐍
```

<a href="fzf"></a>

## [fzf](https://github.com/junegunn/fzf)
- **fzf** - is command line fuzzy finder that be used from the CLI or from within a text editor such as `vim` to quickly find files, a la spotlight search.

> _fzf_ is written in **go** and is asynchronous out of the box.

To search through the command history
<kbd>control</kbd> + <kbd>r</kbd>

To search from files from within the current directory
<kbd>control</kbd> + <kbd>t</kbd>
 
> 🚨 The below is a hacky solution to get fzf working with different brew prefixes

To get the brew prefix
```fish
echo (brew --prefix)
```

- Create the below directory structure with a symlink on *nix to mimic that of macOS
```
/usr/local/opt/fzf/shell/key-bindings.fish
```
- Then symlink `/usr/local/opt/fzf/shell/key-bindings.fish` to
    `~/.config/fish/functions/key-bindings.fish`

<a href="bash-notes"></a>

## BASH Notes

### bass
If bass is installed using a fish plugin manager, simple BASH scripts be run from within fish, ie.
```fish
bash export X=3
```
will properly set env var using fish grammar. 👍

Executing a programs through BASH as a fish shell function, use

```fish
bash -c '$HOME/path/to/mr-fancy-program "$@"' dummy $argv
```

[see](https://stackoverflow.com/questions/27847300)

<a href="useful-links"></a>

## Useful Links 🔗 _in no particular order_
* [Hyperpolyglot - comparing shell syntax](http://hyperpolyglot.org/unix-shells)
* [Useful nuggets about fish shell from the Arch 🏹 wiki](https://wiki.archlinux.org/index.php/Fish)
* [My personal journey to troubleshooting a busted `config.fish`](https://serverfault.com/questions/888936/)
* [Great 👌 writeup for setting up fish shell on macOS](https://ellerbrock.github.io/fish-shell-setup-osx/)
* [GitHub - fish-shell cookbook](https://github.com/JorgeBucaran/fish-shell-cookbook)
* [StackOverflow - Comparing fish-shell to BASH](https://stackoverflow.com/a/29671880/708807)
* [Great 👍 explanation of bracketed paste](https://cirw.in/blog/bracketed-paste)


<a href="todos"></a>

## TODOs

