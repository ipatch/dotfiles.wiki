<a id="contents"></a>

## Contents

- [General Usage](#general-usage)
  - [Working with brace expansion](#working-with-brace-expansion)
- [Scripting](#scripting)
  - [Working with for loops](#working-with-for-loops)
  - [Iterating files with fish](#fish-iterating-files-with-fish)
- [Working with find](#working-with-find)
- [Working with lambda theme](#working-with-lambda-theme)
  - [Lambda theme _sub shells_](#lambda-theme-sub-shells)
    - [Character encoding rabbit hole](#character-encoding-rabbit-hole)
    - [Character encoding rabbit hole _Useful Links_](#character-encoding-rabbit-hole-useful-links)
    - [Character Encoding on macOS](#character-encoding-on-macos)
- [Working with jobs](#working-with-jobs)
  - [Moving a job / process from foreground and running it in the background](#moving-jobs-fg-bg)
- [Searching For Patterns **the_platinum_searcher**](#the-platinum-searcher)
- [Working with lambda theme](#working-with-lambda-theme)
- [Working with jobs](#working-with-jobs)
  - [Moving a jobs _to_ and _from_ foreground to background](#moving-jobs-fg-bg)
- [Working with PATHs](#working-with-paths)
  - [Custom PATH workflow](#custom-path-workflow)
- [Working with aliases](#working-with-aliases)
- [Random Hacky shit](#random-hacky-shit)
- [Working with Functions](#working-with-functions)
- [Working with abbreviations](#working-with-abbreviations)
- [Frameworks](#frameworks)
  - [omf](#omf)
  - [OMF Creating Packages](#omf-creating-packages)
- [fzf](#fzf)
- [Profiling](#profiling)
- [Profiling _Benchmarking_ Performance](#profiling)
- [BASH Notes](#bash-notes)
  - [BASH Working with environment variables](#bash-working-with-env-vars)
  - [Advanced BASH Usage](#advanced-bash-usage)
  - [bass](#bass)
- [Useful Links](#useful-links)
- [Troubleshooting](#troubleshooting)
- [TODOs](#todos)

<a id="general-usage"></a>

## General Usage [🔝](#contents)

To print key codes sent to the terminal using **sed**

```shell
sed -n l
```

Then press a key combination to see what is sent to the terminal, ie. <kbd>alt</kbd> <kbd>←</kbd>

```conf
^[b^[[1;3D
```

> Presently, Sep 23, 2018, fish does not support loading with no configuration, or disabling configuration files or directories.  To get a status of when this might be possible see [this](https://github.com/fish-shell/fish-shell/issues/1256)

To build fish shell from git source on macOS using GNU autotools

```shell
cd $HOME/Library/Caches/Homebrew/fish--git \
git pull origin master \
autoreconf --no-recursive
make
make install
```

> use either **reinstall** or **upgrade**, but not **both**

<a id="working-with-brace-expansion"></a>

### Working a pseudo brace expansion in fish, using _index range expansion_

Contrast to BASH fish shell does not play well with using brace expansion when working with ranges.  That said, fish provides **index range expasion** which works well as a substitue to BASH's brace expansion. 👍

To perform an action in BASH on a range of values

```shell
rm -rf /path/to/mr-fancy-dir-{1..42}
```

To perform the above expression in fish, ie. remove a range of directories or values

```shell
rm -rif (ls /path/to/mr-fancy-dir)[1..42]
```

> The above expression should get the same mileage as bash. 🚗

An alternative 🎸🤘 way to perform a task on a range of values is to use the **seq** command provided by BSD or GNU

```shell
wget http://chrisrjones.com/attachments/(seq 3 10)
```

<a id="scripting"></a>

## Scripting [🔝](#contents)

<a id="fish-working-with-for-loops"></a>

### Working with for loops

To iterate over all the files in a directory and make a change to all files, ie. change all files ending in `.jpg` to `.jpeg`

```shell
for i in *.jpg; mv -iv $i (basename $i .jpg).jpeg; end
```

The above command will change all `.jpg` files to `.jpgeg` in the current working directory.

<a id="fish-iterating-files-with-fish"></a>

### Iterating files with fish

To prepend a sequential numerical value to a directory of files based on their creation date using fish shell.

> fish **does not** evaluate expressions the same way bash or other POSIX shells do.

1. To list all the files in a directory from oldest to newest, ie. oldest at the top of the list, and newest at the bottom of the list.

```shell
ls -tr
```

> The above command will list **just** the basename for the files in a directory and put the oldest file at the top of the outputted list, and new file at the bottom of the list.  The **-r** flag reverses the order. 👍

To iterate over files in a directory a **while** loop can be used.

```shell
set n 0
ls -tr | while read fname
  set n (math $n + 1)
  mv -iv $fname (printf '%02d%s\n' $n $fname)
end
```

> The above command will iterate over the entire list of files in the directory and increment the variable **n** for each file, and the **printf** command will prepend a two digit number to the file name starting with **01** and should sequential number each file based on it's creation date.

Putting the below line at the top of a script file will exit the script if there are any errors.

```shell
set -e
```

☣️  Highly opinionated statement below

> Fish follows a philsophy of avoding special syntax for _things_ that can be expressed as a command, ie. the difference in BASH and fish handle process substitution.

To record a terminal session that **doesn't** record time between key presses or commands but rather records, ie waits for input, but **doesn't** record the time between input, thus allowing for terse terminal session recordings. 👍 there is the `script` command.

> macOS uses the BSD derivative of `script`

To record a terminal session using script on macOS

```shell
script -r /path/to/mr-fancy-script-recording.log
```

To playback the script recording using `script`

```shell
script -p /path/to/mr-fancy-script-recording.log
```

To debug and direct **all** output from a command run via a fish shell

```shell
fish -d 3 /path/to/mr_buggy.fish > /path/to/all/output ^&1
```

More detailed info on redirection with the fish shell [see](https://fishshell.com/docs/current/tutorial.html#pipes-and-redirections)



To create four new files using ___brace___ expansion

```shell
touch {macOS,windows,linux,freebsd}
```

To display the know <kbd>tab</kbd> completions for a command within fish shell.

```shell
fish_update_completions
```

> The above command, `fish_update_completions` requires Python >= 3.x `fish_update_completions` should be run periodically ie. with a cron job to stay current with completions.

then to display a list of completions for a command, ie.

```shell
<command> -
```

<details>
<summary>Screenshot 📸 <a href="http://fishshell.com/assets/img/screenshots/man_completions.png">💳</a></summary>
<img src="https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/fish-tab-completions.png" alt="fish-shell-command-completions">
</details>

> the <kbd>tab</kbd> key must be pressed after inserting the <kbd>-</kbd> to display a list of completions.

To prevent **fish** from _stair stepping emojis_ when using a prompt that has the **right prompt** enabled

<details>
<summary>Screenshot 📸</summary>
<img src="https://i.imgur.com/Gv1auas.png" alt="fish-shell-stairway-to-hell">
</details>

```shell
set -gx fish_emoji_width 2
```

To reload the fish shell environment without closing the current shell session, ie. closing a tab / window in iTerm2.

> The below command is useful when editing files such as `config.fish` and want to see the changes applied in the current session.

```shell
exec fish
```

To see if the current shell / terminal combination can support _italics_

```shell
echo -e "\e[3m foo \e[23m"
```

The above command should print _foo_

<a id="working-with-find"></a>

## Working with find

To remove the executable bits from files with various extensions

```shell
find . \( -iname '*.png' -o -iname '*.jpg' \) -exec chmod 644 '{}' \;
```

<a id="the-platinum-searcher"></a>

## Searching For Patterns [_the_platinum_searcher_](https://github.com/monochromegane/the_platinum_searcher)

To search for a pattern within all text / source code files within the current working directory

```shell
pt [mr-fancy-expression-to-search-for]
```

The above command is quite useful for finding syntax errors that are scattered through a directory structure, and the specific file / line is not specified within standard error output.

<a id="working-with-lambda-theme"></a>

## working with [lambda theme](https://github.com/hasanozgan/theme-lambda)

<a href="lambda-theme-sub-shells"></a>

### lambda theme _sub shells_

> The idea 💡  display a "number in exponential notation" when a subshell is invoked, ie. provide some form / sort of feedback to let the user know if their within a nested shell.

<a id="character-encoding-rabbit-hole"></a>

#### Going back down the character encoding 🐇🕳

How to display a number to a power, ie. 2 to the 2^2 power?

Numbers represented as exponents on a computer screen are referred to as _superscript_.

<a id="character-encoding-rabbit-hole-useful-links"></a>

#### Character Encoding _Useful Links_

- [Mapping codepoints to Unicode encoding form](http://scripts.sil.org/cms/scripts/page.php?site_id=nrsi&id=iws-appendixa)
- [Unicode.org _Unicode Subscripts & Superscripts_](https://unicode.org/charts/PDF/U2070.pdf)
- [console codes](http://man7.org/linux/man-pages/man4/console_codes.4.html)

<a id="character-encoding-on-macos"></a>

#### Character Encoding _macOS_

To input a specific Unicode character by its four digit sequence using the `Emoji & Symbols` contextual menu in macOS

1. Bring up the **Emoji & Symbols** macOS native contextual menu, and to input a-_superscript 2_ input <kbd>u+00b2</kbd> into the menu, and a superscript ² should become selectable within the context menu.

<a id="working-with-jobs"></a>

## Working with jobs

<a id="moving-jobs-fg-bg"></a>

### Moving a job / process from foreground and running it in the background

1. If a job is running the foreground of an interactive shell, thus not allowing the user to interact with the shell, the process can be suspended with <kbd>control</kbd>+<kbd>z</kbd>
2. Then the process can be moved to the _background_ with `bg` command.
> The above `bg` command will unsuspend the process and resume its operation.
3. To keep the process running after the interactive shell session has been exited from, run `disown`

> If the process is running the background and needs to be moved to the foreground of an interactive shell session use the `fg` command.

<a id="working-with-paths"></a>

## Working with the PATH environment variable

To display a list of entries contained in the PATH environment variable

```shell
pretty-path
```

> The above command is dependent on the **pretty-path** fish function being setup in the fish shell environment

To manually prepend a directory to the `$PATH`

```shell
set PATH /path/to/fancy/dir/of/bin $PATH
```

To erase a path from the outputted list

```shell
set -e PATH[<the_number_of_the_path_entry_to_delete>]
```

Example

```shell
set -e PATH[3]
```

Credit [💳](https://github.com/fish-shell/fish-shell/issues/2639#issuecomment-301896209)

An alternative way to remove a path entry from `$PATH`

```shell
set PATH (string match -v /some/path/entry $PATH)
```

<a id="custom-path-workflow"></a>

### Custom PATH workflow

If modifying PATH entries in stored in **001_load_paths.fish** then a couple of steps will be required to update all interactive fish shell instances.

1. Remove unecessary PATH entries from **001_load_paths.fish**
2. Remove paths from fish using the **path_remove** fish function
> **path_remove** only needs to be invoked once in a single interactive fish shell.
3. If running a bunch of different interactive fish shell instances within tmux, save the configuration, then detach from tmux, and kill the detached session.
4. Start a new tmux session, restore tmux from saved session, all interactive fish shells have the updated path entries.

<a id="working-with-aliases"></a> [🔝](#contents)

## Working with aliases

To print a list of aliases for the current fish session

```shell
alias
```

To remove an alias [💳](https://stackoverflow.com/a/22538401/708807)

```shell
functions -e <name_of_alias>
```

Example,

```shell
functions -e less
```

<a id="random-hacky-shit"></a>

## Random hacky shit

Created the below alias on both *nix and macOS* to allow tmux to find fish stored
in a centeral location.

```shell
ln -sf (which fish) /bin/fish
```

<a id="working-with-functions"></a>

## Working with Functions [🔝](#contents)

To print the description for a custom function

```shell
functions --details -v <name_of_custom_function>
```

Example

```conf
╭─capin at rogue in /opt/Code/dotfiles (master ✔)
╰─λ functions --details -v toggle_homebrew_python_path                                121 < 14:18:21
/Users/capin/.config/fish/functions/toggle_homebrew_python_path.fish
autoloaded
1
scope-shadowing
toggle homebrew python 🐍
```

<a id="working-with-abbreviations"></a>

## Working with abbreviations

> ⚠️  With recent version of fish abbreviations are stored as universal variables, that said all universal variables can be edited by modifying `~/config/fish/fish_universal_variables` file, as opposed to removing manually using `abbr -e [mr-fancy-abbr]`.

<a id="frameworks"></a>

## Frameworks

<a id="omf"></a>

### OMF [_oh-my-fish_](https://github.com/oh-my-fish/oh-my-fish)

To list installed packages / themes

```shell
omf list
```

To update a package or theme, ie. [neolambda](https://github.com/ipatch/theme-neolambda)

```shell
omf update neolambda
```

To update the oh-my-fish framework itself

```shell
omf update omf
```

OMF _oh-my-fish_ stores the contents of a plugin / package in

```conf
$HOME/.local/share/omf/pkg
```

<a id="omf-creating-packages"></a>

### OMF _Creating Packages_

A guide for creating a theme / plugin for omf can be found [here](https://github.com/oh-my-fish/oh-my-fish/blob/master/docs/en-US/Packages.md)

<a href="fzf"></a>

## [fzf](https://github.com/junegunn/fzf)

- **fzf** is command line fuzzy finder that be used from the CLI or from within a text editor such as `vim` to quickly find files, a la spotlight search.

> _fzf_ is written in **go** and is asynchronous out of the box.

To search through the command history
<kbd>control</kbd> + <kbd>r</kbd>

To search from files from within the current directory
<kbd>control</kbd> + <kbd>t</kbd>

> 🚨 The below is a hacky solution to get fzf working with different brew prefixes

To get the brew prefix

```shell
echo (brew --prefix)
```

- Create the below directory structure with a symlink on *nix to mimic that of macOS

```conf
/usr/local/opt/fzf/shell/key-bindings.fish
```

- Then symlink `/usr/local/opt/fzf/shell/key-bindings.fish` to `~/.config/fish/functions/key-bindings.fish`

<a id="profiling"></a>

## Profiling

> Unlike other shells fish does not have a **builtin** `time` command, so rely on using the systems `time` command; usually located at `/usr/bin/time`

To get a ballpark figure of how long a program takes to process on a *nix system*

```shell
/usr/bin/time make
```

on macOS

To print / profile how long it takes to launch an interactive fish shell

```shell
/usr/bin/time -l fish -ic exit
```

> ~~As of April 10, 2018 fish v2.7.1 with my current dotfiles is taking ~ 0.88 seconds to launch an interactive shell session. 🙄~~
> As of December 6, 2018, an interactive fish shell launches in ~ 0.73 seconds or 730 milliseconds

Fish also has a builtin command flag of `-p` or `--profile` that writes profiling information to `PROFILE_FILE` environment variable.

A useful command for profiling fish

```shell
fish --profile /tmp/fish.prof -c 'true'; sort -nk1 /tmp/fish.prof | tail -n 20
```

A more verbose profiling solution for measure launch time of fish

```shell
fish -p /path/to/mr-fancy-profile.txt -c exit
```

> The unit of measurement in mr-fancy-profile.txt are microseconds.

<a id="bash-notes"></a>

## BASH Notes _mostly unsorted_

_Question_ Does BASH support datatypes the way other languages such as _python_ or _javascript_ have _float_ _int_ _object_ _array_ ..etc, etc.

_Answer_ In short, BASH does not support traddtional _data types_ that the above mentioned languages support, however it does support some basic _data types_ such as _int_ and _String_, and that's about it, [see this](https://stackoverflow.com/a/29840856/708807) for more information.

When developing a bash script sometimes it may be useful to call a single function from a script, and run just that function from the script and *NOT* run any other function from the script.  There is a _sort of_ way this can be done, by using `source` to load the shell/BASH script within the current interactive bash session, and then a function can be called from that script

```shell
echo "example"
source `~/.local/bin/script.sh
singleFunction
```

A non interactive way to debug a BASH script

```shell
#!/bin/bash -x
```

> Place the above line at the top of the bash script

To syntax check a BASH script

```shell
bash -n /path/to/bash/script.sh
```

To test / print / log the entire BASH login process

```shell
env -i bash --login -xv
```

<a id="bash-working-with-env-vars"></a>

### BASH Working with environment variables

To unset an environment variable in BASH

```shell
unset [env-var]
```

<strong>Ex</strong>

```shell
unset HOST_CC
```

To list all exported variables and functions

```shell
export -p
```

**aliases** should be placed within `$HOME/.bashrc` or `$HOME/.bash_aliases`.

> Make sure **bash** sources the `.bash_aliases` file if it is used.

To add an alias for BASH place the custom shell alias within the `~/.bashrc` file.

To add a custom PATH to the BASH environment, ie. `/mr/fancy/pants/path/` add it to `$HOME/.bashrc` ie.

```conf
PATH=/mr/fancy/pants/path:$PATH
```

To lint, ie. check a bash script for syntax errors

```shell
bash -n mr-fancy-bash-script.sh
```

To use a **no-op** instruction with BASH

```shell
if [ `id -un` = capin ] ; then
  echo "yup its me"
elif [ `id -un` = root ] ; then
  : # `:` is the no-op instruction
else # everyone else
  echo "erbody else"
fi
```

To test a file / directory is writeable use `[ -w` within a shell script.

To change all files in a directory with an **sh** extension to have an executable user bit.

```shell
find /path/to/dif -name "*.sh" -execdir chmod u+x {} +
```

<a id="advanced-bash-usage"></a>

### Advanced BASH Usage 🙄

When working with a BASH script and the **return** keyword is used within a function and the criteria / condition is meet and the **return** keyword is executed the BASH script will exit of of the current function regardless if more lines within the function could have been executed.

To pad a directory of files with `000` etc, so listing the files, will print the files in a more sane order, useful for viewing files in "correct" order.

1. pad all existing files with a set of zeros

```shell
for f in mr-fancy-file[0-9]*; do mv $f `printf mr-fancy-file%05d ${f#mr-fancy-file}`; done
```

> **OPTIONAL** if desired reapply extension to modified files

2. reapply extension

```shell
for f in *; do mv "$f" "f.mr-fancy-file-extension"; done
```

---

another alternative way to rename a directory of files with incrementing numbers<br /> 
ie. `file name with spaces.mp4` to `001.file name with spaces.mp4` is see below link

https://askubuntu.com/a/1095649/134740 requires installing the perl script rename ie. `brew install rename`

<a id="bass"></a>

### bass

If bass is installed using a fish plugin manager, simple BASH scripts be run from within fish, ie.

```shell
bash export X=3
```

will properly set the env var using fish grammar. 👍

Executing a programs through BASH as a fish shell function, use

```shell
bash -c '$HOME/path/to/mr-fancy-program "$@"' dummy $argv
```

[see](https://stackoverflow.com/questions/27847300)

<a id="useful-links"></a>

## Useful Links 🔗 _in no particular order_

- [fish shell wild card expasion](https://github.com/fish-shell/fish-shell/issues/683#issuecomment-16752705)
- [Hyperpolyglot - comparing shell syntax](http://hyperpolyglot.org/unix-shells)
- [Useful nuggets about fish shell from the Arch 🏹 wiki](https://wiki.archlinux.org/index.php/Fish)
- [My personal journey to troubleshooting a busted `config.fish`](https://serverfault.com/questions/888936/)
- [Great 👌 writeup for setting up fish shell on macOS](https://ellerbrock.github.io/fish-shell-setup-osx/)
- [GitHub - fish-shell cookbook](https://github.com/JorgeBucaran/fish-shell-cookbook)
- [StackOverflow - Comparing fish-shell to BASH](https://stackoverflow.com/a/29671880/708807)
- [Great 👍 explanation of **bracketed paste**](https://cirw.in/blog/bracketed-paste)

<a id="troubleshooting"></a>

## Troubleshooting

Fish provides a `bind` builtin / command to work with key bindings when using an interactive fish shell session.

> To paste text on the CLI using fish use <kbd>control</kbd> + <kbd>v</kbd> and text stored in the system clipoard should be pasted at the prompt.

To list all the different **modes** fish provides when working with key bindings

```fish
bind -L
```

should output something like

```conf
default
paste
```

<a id="todos"></a>

## TODOs

- [ ] better organize the notes about using `bass` with fish shell, ie. don't put them in with `BASH Notes`
