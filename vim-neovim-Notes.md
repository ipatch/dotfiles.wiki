<!-- Adding a newline or <CR> in a markdown list, ie. the `#Contents` will double space ALL items in the list. -->

<a href="contents"></a>

## Contents
- [General](#vim-general)
- [Install Vim & Neovim via brew](#vim-install-via-brew)
- [File Structure](#vim-file-structure)
- [Working with buffers](#vim-working-with-buffers)
- [Working with autocommands](#vim-working-with-autocommands)
- [Searching for Patterns _the platinum searcher_](#searching-for-patterns-pt)
- [Getting Italic font working](#getting-italic-font-working)
- [Python Support](#python-support)
- [Working with Cursor ___color & shape___](#working-with-cursor-color-and-shape)
- [Working with `netrw`](#working-with-netrw)
- [Working with wildmenu](#working-with-wildmenu)
- [Spell Checking](#spell-checking)
- [Visual Block mode](#visual-block-mode)
- [Documentation](#documentation)
- [Working with tabs](#working-with-tabs)
- [Profiling](#nvim-profiling)
- [Plugins](#plugins)
  - [Working with Plugins](#working-with-plugins)
  - [Working with `fzf` in Vim & Neovim](#working-with-fzf-in-vim-and-neovim)
  - [Working with minpac](#working-with-minpac)
  - [Airline](#airline)
    - [**Useful Links** airline](#useful-links-airline)
  - [Deoplete](#deoplete)
    - [Deoplete](#deoplete-troubleshooting)
  - [Plugin Definitions](#plugin-definitions)
  - [Plugin **Useful Links**](#plugin-useful-links)
- [Working with Vimscript](#working-with-vimscript)
  - [Find and Replace](#find-and-replace)
- [Vimscript **Useful Links**](#vimscript-useful-links)
  - [Writing custom code folds](#writing-custom-code-folds)
    - [**Useful Links** Code Folds](#useful-links-code-folds) 
- [Troubleshooting](#troubleshooting)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="vim-general"></a>

## General [🔝](#contents)

> `has()` checks for **features**

To get a list of features supported by Vim or Neovim

```vim
:h feature-list
```
That said, `mkview` is a command, and not a feature.

To check if Vim or Neovim suports a command in a Vimscript file, ie. `.vim`

```vim
exists(':mr42fancy') == 2
```

> `2` will do an exact literal string match for `mr42fancy`.

To print a statement to _messages_

```vim
echom 'mr fancy message'
```

To clear messages in Vim / Neovim

> The below command requires Vim 7.4.1735

```vim
:messages clear
```

To set the syntax highlighting for a specific file, using a specific formatting

```vim
:set syntax=[LANGUAGE]
```

**Ex**

To set the stynax for a **.babelrc** file

```vim
:set syntax=json
```

<a href="vim-install-via-brew"></a>

## Installing Vim using Linuxbrew _clipboard support_ [🔝](#contents) 

> To get clipboard support working with Vim when installing Vim 8.x on Debian, make sure the following dependencies have been installed.

1. `libx11-dev`
2. `libxtst-dev`

```shell
apt-get install libx11-dev libxtst-dev
```

If Vim has already been installed via brew it can be reinstalled,

```shell
brew -v reinstall --build-from-source --with-client-server vim
```

To test if `xclip` is working within a remote ssh session

```shell
echo "copy me" | xclip -selection clipboard
```

To print all variables and variable values ie. `python_host_prog` assigned within Vim or Neovim

```vim
:let
```

To copy all lines of an open buffer to the system clipboard

```vim
:%y+
```

To display a list of commands in Vim or Neovim

```vim
:Commands
```

To display the **decimal**, **octal**, and **hex** representation of a character in Vim

<kbd>g</kbd> + <kbd>a</kbd>

To repeat the previous command or last operation

<kbd>.</kbd>

To show the current running version of Vim or Neovim

```vim
:version
```

To reload the current buffer

```vim
:edit
```

or

```vim
:source %
```

To start Vim or Neovim without loading a `.vimrc` configuration file

```fish
vim -u NONE
```

<a href="vim-file-structure"></a>

### File Structure _General_ [🔝](#contents)

To override default settings for specific filetypes use the `after` directory located within `$HOME/.vim`, ie. for specific settings related to python

```shell
$HOME/.vim/after/ftplugin/python.vim
```

Vim and Neovim allow creating a new file / buffer within a directory that does not yet exist, so it can become problematic to save the newly created file / buffer to disk if the containing directory doesn't exist on the file system.

To work around the above mentioned scenario use the key binding within [**mappings.vim**](https://github.com/ipatch/dotfiles/blob/master/editors/vim/vim/plugin/mappings.vim#L55) file present within this dotfiles repo.

<kbd>leader mkd</kbd>

or run the below command from within Vim

```vim
!mkdir -p %:p:h
```


To get a high level overview of settings in Vim & Neovim

```vim
:browse options
```

To print out all the options / settings enbabled for the active buffer

```vim
:browse set
```

To check and see if python 3 support is working with Neovim

```vim
:echo has('python3')
```

To check to see if Vim or Neovim was compiled with a specific setting

```vim
:echo has('[mr-fancy-setting]')
```

ie.

```vim
:echo has('clipboard')
```

To check and see which particular clipboard is being used, ie. `unnamed` or `unnamedplus`

```vim
:set clipboard?
```

For more information see:

```vim
:h version
:h has(
:h feature-list
```

To toggle `VISUAL` mode

<kbd>v</kbd>

To toggle invisible characters

```vim
:set list!
```

To exit `PASTE` mode

```vim
:set nopaste
```

To change the mode to **visual-block** or **v-block**

<kbd>control</kbd>+<kbd>v</kbd>

To switch between an open and closing parentheses `(` or curly brace `{` press <kbd>%</kbd> in `NORMAL` mode.

To inspect the runtimepath

```vim
:set rtp?
```

To print a list of all scripts in the order in which they were loading at runtime

```
:scriptnames
```

To print the current working directory

```vim
:pwd
```

To change the local working directory

```vim
:lcd
```

To print the `$VIMRUNTIME` path

```vim
echo $VIMRUNTIME
```

To redraw the UI elements, ie. User Interface

<kbd>control</kbd> + <kbd>l</kbd>

To print / return the value of a setting

```vim
:set option?
```

ie.

```vim
:set autoindent?
```

To see where a particular setting is being set ie. which file and line is issuing the setting.

```shell
:verbose set option?
```

ie.

```vim
:verbose set termguicolors?
```

To display the current key mappings for **normal**, **visual**, **insert**

```vim
:nmap
```

```vim
:vmap
```

```vim
:imap
```

To display all key mappings within a Neovim session

```vim
:map
```

To display a value of an environment variable within a Neovim session

```vim
:echo [$MR_FANCY_ENV_VAR_01, $MR_FANCY_ENV_VAR_02]
```

ie. to display the values of the below environment variables within Neovim

```vim
:echo [$LANG, $LC_CTYPE, $LC_ALL]
```

<a href="vim-working-with-buffers"></a>

## Working with buffers [🔝](#contents)

To reload all buffers, ie. will update code folds when new ones are added

```vim
:bufdo e
```

To display a list of open buffers

```vim
:ls
```

To switch to the previous buffer

```vim
:bp
```

To switch to the new buffer

```vim
:bN
``` 

<a href="vim-working-with-autocommands"></a>

## Working with **autocommands**, ie. `autocmd` [🔝](#contents)

**Protip** when working with autocommands, and expiermenting with new features in `.vimrc` or `init.vim` make certain to enclose `autocmd!` within an `augroup` block or the `autocmd!` will be reloaded, and **NOT** flush out the previously defined `autocmd!`, thus slowing Vim & Neovim exponentially with each reload of a configuration file.

A proper way to define autocommands within a `.vimrc`

```vim
augroup customColorscheme
  " Clear the group
  autocmd!
  autocmd ColorScheme * call CustomHighlights()
augroup END
```

<a href="vim-searching-for-patterns-pt"></a>

## Searching For Patterns [_the_platinum_searcher_](https://github.com/monochromegane/the_platinum_searcher)

To search for a pattern within all text or source code files within the current working directory

```shell
pt [mr-fancy-expression-to-search-for]
```

The above command is quite useful for finding syntax errors that are scattered through a directory structure, and the specific file / line is not specified within standard error output.

<a href="working-with-cursor-color-and-shape"></a>

<a href="working-with-splits"></a>

## Working with Splits

Vim can create horizontal vertical splits within a Vim session.

To create a vertical split within Vim

```vim
:vsplit
```

To create a horizontal split using a Vim command

```vim
:split
```

> The above split commands will create a split with the same buffers in the new split, ie. think of a split as a pseudo window that contains a list of **buffers**, and the above commands will create a new window based on the buffers in the previous window.

To create a split to **NOT** use the previous open buffers from the prior window

```vim
:sp 0
```

> The above command will create a split with a buffer named **0** however the previously open buffer in the previos window will not be shown in the new split.

> A split can also be created by specifying a path to a different file.

**Ex**

```vim
:sp ./path/to/README.md
```

> With my current Vim configuration a horizontal split be created below the current buffer with the **README.md** file contained within the split.

To create a **vertical** split using key bindings

<kbd>control</kbd> + <kbd>W</kbd> then <kbd>v</kbd>

To create a **horizontal** split using key bindings

<kbd>control</kbd> + <kbd>W</kbd> then <kbd>S</kbd>

> Yes, that is a capital **S** and not a lower case *s*

To close all splits other than the active split / _window_

```vim
:on
```

> Buffers can be accessed across multiple splits. 🤘

To learn more about using splits within Vim

```vim
:h opening-window
```

## Working with Cursor Color and Shape

<a href="getting-italic-font-working"></a>

## Getting Italic font working

- First, make sure the terminal can support _italics_

```fish
echo -e "\e[3m foo \e[23m"
```

To get italic support working with Neovim the below line is required 🎖

```vim
highlight Comment gui=italic
```

- Credit: [StackOverflow - see _Franey's_ comment](https://stackoverflow.com/a/21077380/708807)


<a href="working-with-sessions-and-views"></a>

## Working with Sessions and Views

___TL;DR___
- session files can store the state of all open buffers and much more.
- views can store the state of code folds and cursor position within a buffer. 

```vim
:h sessionoptions
```

```vim
:h viewoptions
```

<a href="working-with-sessions-and-views-manually-invoking"></a>

### Working with Sessions and Views **Manually Invoking**

To manually create a session file for the current Vim session

```vim
:mks ~/.vim/tmp/sessions/[mr-fancy-session.vim]
```

To manually create a view file that preserves code fold for the current session

```vim
:mkview ~/.vim/tmp/views/[mr-fancy-view.vim]
```

> If an existing `session.vim` or `view.vim` file exists the `!` option can be specified when running `mks` or `mkview`

ie.

To update a session file

```vim
:mks! ~/.vim/tmp/sessions/[mr-fancy-session.vim]
```

<a href="python-support"></a>

## Python Support

<a href="python-support-remove-anaconda"></a>

### Python Support **Uninstalling anaconda**

To uninstall anaconda on macOS follow the instructions provided by the below link.
[Official _anaconda uninstall_](https://docs.anaconda.com/anaconda/install/uninstall)

### Python Support **Setting Up Python 2/3**

> 🚨 Make certain that a Homebrew / Linuxbrew python is not the $PATH when trying to install a particular version of Python using `pyenv`, especially on a Linux box.

To setup different versions of Python for a particular user, use [pyenv](https://github.com/pyenv/pyenv)

> pyenv can be installed via homebrew or cloning the github repo `pyenv/pyenv`  I chose the latter because I was running into issues using the homebrew version of pyenv.

To install pyenv on macOS

```fish
git clone https://github.com/pyenv/pyenv $code/python/pyenv
```

To update the list of available pythons to install

```fish
cd $PYENV_ROOT; git pull
```

To get virtualenv support with python install [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv)

```fish
git clone https://github.com/pyenv/pyenv-virtualenv $PYENV_ROOT/plugins/pyenv-virtualenv
```

Once those two packages have been installed, one can begin installing different versions of python.

> On Debian some additional packages will need to be installed in order for python 2.7.14 to be installed, ie. `libbz2-dev` and 

To get verbose output when building python using pyenv

```fish
pyenv install -v 2.7.14
```


```fish
pyenv install 2.7.14
```

To setup a **virtualenv** named _neovim2_ for the `python-neovim` provider packages


```fish
pyenv virtualenv 2.7.14 neovim2
```

To activate the **neovim2** virtual environment

```fish
pyenv activate neovim2
```

To install the **neovim** python module for Neovim within the **neovim2** virtualenv

```fish
pip install neovim
```

> The above command `pip install neovim` works for both neovim2 and neovim3 virtual environments.

To print the path for the python executable for the **neovim2** env

```fish
pyenv which python
```

> 🚨  when providing the path for the python executable in `init.vim` **MAKE CERTAIN** to use the full path, ie. **DON'T** use the `$HOME` env var or else `:checkhealth` will fail.

Add the above **python** path to **init.vim**

To activate the **neovim2** virtualenv

```fish
pyenv activate neovim2
```

To exit out of either virtualenv

```fish
pyenv deactivate
```

To remove a virtualenv created with `pyenv` and `pyenv-virtualenv`

```fish
pyenv uninstall [name-of-virtualenv]
```

To check and see if vim is compiled with either python2 or python3 support

```vim
:version
```

To get detailed help information about the python providers for Neovim

```vim
:help provider-python
```

> Vim only supports python 2 or python 3, but not both at the same time.

Neovim can support both Python 2 and Python 3 at the same time.

To check and see if Neovim supports Python 3

```vim
:py3 print('hello')
```

<a href="useful-links-python-support"></a>

### Useful Links **Python Support**

- [blog _getting Neovim setup to work with python {2,3}_](https://sk1u.com/blog/2018/04/16/pyenv-neovim)

<a href="working-with-tabs"></a>

## Working with Tabs

> Each vim tab contains it's own unique splits.

To create a new tab within a session 

```vim
:tabnew
```

To focus on the next tab<br />
<kbd>g</kbd>+<kbd>t</kbd><br />
To focus on the previous tab<br />
<kbd>g</kbd>+<kbd>T</kbd>

To move to the next tab
<kbd>g</kbd> + <kbd>t</kbd>

To move to the previous tab
<kbd>g</kbd> + <kbd>T</kbd>

<a href="working-with-wildmenu"></a>

## Working with wildmenu

When the wildmenu is present for navigating between files and one wants to `cd` into a directory use the <kbd>↓</kbd> _down arrow_ on the keypad to go into the selected directory.

<a href="working-with-netrw"></a>

## Working with `netrw` ie. file explorer

To toggle a vertical file explorer, ie. `netrw` to left of the current buffer

```vim
:Vex
```

To create a new file within the current working directory

```vim
:%
```
then input filename.

To create a new directory using `netrw` <kbd>d</kbd>

To rename the current highlighted directory using `netrw` <kbd>R</kbd>

To close a `netrw` buffer,
1. find the buffer number with `:ls`
2. close the buffer with `:bd[#]`, ie. `:bd42`

<a href="spell-checking"></a>

## Spell Checking

To enable spell checking in vim

```vim
set spell
```

> A dictionary file may need to be downloaded before spell checking can be enabled.

To add a "misspelled" word to a local dictionary file

<kbd>z</kbd> then <kbd>g</kbd>

To remove a "misspelled" word from a local dictionary file

<kbd>z</kbd> then <kbd>w</kbd>

To correct a misspelled word

<kbd>z</kbd> + <kbd>=</kbd>

> The above commands must be run from **command** mode

<a href="visual-block-mode"></a>

## Visual Block Mode

To insert into `visual block mode`
<kbd>ctrl</kbd>+<kbd>v</kbd>

Then select which lines you would like the repeated text to appear on.

Then go into `visual insert mode` with <kbd>shift</kbd>+<kbd>i</kbd>

Then type out what you want repeated and it will appear in the buffer after exiting insert mode.

When working in `visual block mode` to toggle between opposing corners when drawing a rectangular region.
<kbd>o</kbd>

<a href="documentation"></a>

## Documentation

To launch the help system within nvim

```vim
:help
```

To generate documentation for installed plugins

```vim
:helptags ALL
```

To write to / save a file opened in nvim without having proper permissions

```vim
:w !sudo tee > /dev/null %
```

> For a deeper understanding of what the command is doing [see](https://stackoverflow.com/a/7078429/708807)

> see [🙈](https://superuser.com/a/785016/148584) for more info.<br />

To adjust the indentation of a particular line within a file

<kbd>></kbd><kbd>></kbd>

To auto indent a line in vim

<kbd>=</kbd><kbd>=</kbd>

To paste code from the clipboard with indentation

```vim
:set paste
```

<a href="nvim-profiling"></a>

## Neovim profiling

To record the startup time of vim / nvim and load the startup time in a file

```fish
nvim --startuptime /tmp/nvim.log 
```

<a href="plugins"></a>

## Plugins

<a href="plugin-definitions"></a>

### Plugin **Definitions**

- **minpac** - is a lightweight plugin manager written around the new **packages** and **jobs** features introduced in Vim 8.x and Neovim 0.2.x
- **vim-projectionist** - a handy plugin for opening a source file's counterpart.
- **vim-multiple-cursors** - the name kind of says it all.
- **limelight.vim** - grey out code blocks that don't have focus
- **ALE** - a useful plugin for linting various source code files 
- **Deoplete** - inline completion for Neovim.
- **vim-markdown-composer** - preview the current `.md` document in the default browser.

<a href="working-with-minpac"></a>

### Working with [minpac](https://github.com/k-takata/minpac)

minpac builds on top vim's job-control features introduced in Vim 8.

To print a log of messages from running `PackUpdate`

```vim
:messages
```

To remove a plugin installed with minpac
1. Remove the `call minpac#add('author/plugin-name')` from your `.vimrc`
2. Save the `.vimrc`
3. 
```vim
source %
```
4. Then invoke the `clean` function from minpac

```vim
call minpac#clean()
```

> I wrote a custom minpac binding to invoke the `clean` function with the below command.

```vim
:PackClean
```

Minpac stores plugins downloaded from git repositories in the following directories

```fish
$dots/editors/vim/vim/pack/minpac/start
```
or

```fish
$HOME/.vim/pack/minpac/start/
```

To generate help tag files for plugins maintained by minpac

```vim
helptags ALL
```

> When running **minpac#update()** tag files will be generated.

<a href="working-with-plugins"></a>

### Working with Plugins

To print all loaded vim scripts on a seperate line

```vim
:scriptnames
```

<a href="working-with-fzf-in-vim-and-neovim"></a>

#### Working with `fzf` within Vim & Neovim

___TODO___ flesh commands that can be used with `fzf` and Vim to search for specific contents within a project, ie. the source files that comprise a project.

In the meantime, use [the_platinum_searcher](https://github.com/monochromegane/the_platinum_searcher) to search for specific terms within source files, ie.

To search for a miss spelling of `ProTypes` within a React project

```fish
pt ProTypes
```

The above command will search through the entire project for the syntax error and print the offending file along with the line the error occurs on to STDOUT.

<a href="airline"></a>

#### Airline

<a href="useful-links-airline"></a>

##### Useful Links **airline**

- [StackExchange - fix status bar symbols](https://vi.stackexchange.com/questions/3359/how-do-i-fix-the-status-bar-symbols-in-the-airline-plugin)

<a href="deoplete"></a>

#### Deoplete

<a href="deoplete-troubleshooting"></a>

##### Deoplete **troubleshooting**

> The below no longer applies to my setup because I switched to `pyenv` to manage pythons.

If Deoplete whines about missing `neovim` python module / plugin, run the below command

```fish
pip3 install --upgrade neovim
```

<a href="plugin-definitions"></a>

### Plugins **Useful Links**

- [vim-projectionist](https://github.com/tpope/vim-projectionist)
- [limelight.vim](https://github.com/junegunn/limelight.vim)

<a href="working-with-vimscript"></a>

## Working with Vimscript

To get some help writing Vimscripts

```vim
:help usr_40.txt
```

```vim
:help function-list
```

To do string equality on a variable using **Vimscript**

```vim
if actor ==? 'Michael Keaton'
  echom 'I am Batman!'
else
  echom 'No sir ree bob'
endif
```

> **==?** performs case insensitive pattern matching
> **==#** peforms case sensitive pattern matching



When writing a function in Vimscript make sure the function name begins with a captial letter.

```vim
function MrFancyFucntion()
  echo "Hey, There"
endfunction
```

<a href="find-and-replace"></a>

### Find and Replace

To replace a `mr-fancy` with `mr-fancy-pants`

```vim
:s/mr-fancy/mr-fancy-pants
```

To replace ___all occurances___ of `mr-fancy` with `mr-fancy-pants`

```vim
:s/mr-fancy/mr-fancy-pants/g
```

<a href="useful-links-vimscript"></a>

### Useful Links **Vimscript**

- [**IBM** Scripting Vim](https://www.ibm.com/developerworks/library/l-vim-script-1/) 

<a href="writing-custom-code-folds"></a>

### Writing Custom Code Folds

To get the current fold method being used in a vim buffer

```vim
:set foldmethod?
```

If the fold method is set to `expr` `:set foldexpr?` will print the current `expr`

To print the current fold expression for a particular file / buffer

```vim
:set foldexpr?
```

To get native vim help for fold expressions

```vim
:help fold-expr
```

To expand all _code folds_
<kbd>z</kbd>+<kbd>shift</kbd> then <kbd>o</kbd>

To collopase all _code folds_
<kbd>z</kbd>+<kbd>shift</kbd> then <kbd>m</kbd>

<a href="useful-links-code-folding"></a>

#### Useful Links **Code Folding**

- [vimcasts.org - setup custom markdown code folding expr](http://vimcasts.org/episodes/writing-a-custom-fold-expression/)
- [YouTube - wincent](https://www.youtube.com/watch?v=oqYQ7IeDs0E&list=PLwJS-G75vM7kFO-yUkyNphxSIdbi_1NKX&index=2)
- [stackexchange.com - code folding](https://unix.stackexchange.com/a/336537/33002)
- [learnvimscriptthehardway _Advanced Folding_](http://learnvimscriptthehardway.stevelosh.com/chapters/49.html)

<a href="troubleshooting"></a>

## Troubleshooting

If Vim or Neovim is getting sluggish when starting up, profile the start time

```fish
vim --startuptime ~/logs/nvim-boot-time.log
```

To see example an example a bad / good startup time / performance

<details>
<summary>📸  ⌚︎ Profiling startup time</summary>

![Vim startup time profiling](https://i.imgur.com/QTvYCZ2.png)

</details>

<a href="useful-links"></a>

## Useful Links

- [nice 👍 little write up about your 👩‍⚕️ brain on vim](http://kevinw.github.io/2010/12/15/this-is-your-brain-on-vim/)
- [Viemo - Vim Videos](http://derekwyatt.org/vim/tutorials/)

<a href="todos"></a>

## TODOs
- [x] ~~~do some research on `vim-projectionist`~~~
