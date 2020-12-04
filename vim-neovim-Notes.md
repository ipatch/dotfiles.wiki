<!-- Adding a newline or <CR> in a markdown list, ie. the `#Contents` will double space ALL items in the list. -->

<a id="contents"></a>

## Contents

- [General](#vim-general)
- [Install Vim & Neovim via brew](#vim-install-via-brew)
- [File Structure](#vim-file-structure)
- [Working with buffers](#vim-working-with-buffers)
- [Working with autocommands](#vim-working-with-autocommands)
- [Searching for Patterns _the platinum searcher_](#vim-searching-for-patterns-pt)
- [Working with Cursor color and shape](#vim-working-with-cursor-color-and-shape)
- [Working with Splits](#vim-working-with-splits)
- [Working with Italic Fonts](#vim-working-with-italic-fonts)
- [Working with Sessions and Views](#vim-working-with-sessions-and-views)
  - [Manually creating sessions and views](#vim-manually-creating-sessions-and-views)
- [Python Support](#vim-python-support)
  - [Python Support _Anaconda_](#vim-python-support-anaconda)
  - [Python Support _Setup_](#vim-python-support-setup)
- [Working with Cursor ___color & shape___](#vim-working-with-cursor-color-and-shape)
- [Working with Tabs](#vim-working-with-tabs)
- [Working with wildmenu](#vim-working-with-wildmenu)
- [Working with `netrw`](#vim-working-with-netrw)
- [Spell Checking](#vim-spell-checking)
- [Visual Block mode](#vim-visual-block-mode)
- [Working with Documentation in Vim](#vim-documentation)
- [Neovim Profiling](#nvim-profiling)
- [Vim & Neovim Plugins](#vim-plugins)
  - [Vim & Neovim Plugin Definitons](#vim-plugin-definitions)
  - [Working with minpac](#vim-working-with-minpac)
  - [Working with `fzf` in Vim & Neovim](#vim-working-with-fzf)
  - [Working with Airline](#vim-working-with-airline)
  - [Working with Deoplete](#vim-working-with-deoplete)
- [Working with Vimscript](#vim-working-with-vimscript)
  - [Find and Replace](#vim-find-and-replace)
  - [Vimscript _Useful Links_](#vim-useful-links-vimscript)
  - [Writing custom code folds](#vim-vimscript-custom-code-folds)
    - [Useful Links _Code Folds_](#vim-vimscript-useful-links-code-folds)
- [Troubleshooting](#vim-troubleshooting)
- [Useful Links](#vim-useful-links)
- [TODOs](#vim-todos)

<a id="vim-general"></a>

## General [🔝](#contents)

To jump to / go to _goto_ file under cursor (useful for working with web based projects)

```
gf
```

the above key binding while in **normal mode** will open the file under the cursor in a new buffer and bring the buffer to the foreground for viewing / editing [learn more](https://vim.fandom.com/wiki/Open_file_under_cursor)

To toggle / switch a word from UPPERCASE to lowercase in Vim, highlight the word _(visual block works)_ and then from command mode press <kbd>~</kbd>

```vim
~
```

### Working with shell commands in a vim buffer

**tags** shell vim external sh command cmd vim buffer

An external shell command can modify the current contents of a Vim buffer.  One such example is working with binary plist files on macOS, as the **Info.plist** files used to store settings for **Xcode.app** and **Simulator.app** are in a binary plist format.

To convert a binary plist file to a readable XML format from a CLI

```shell
plutil -convert xml1 /path/to/binary.plist
```

To convert a XML formatted plist file to binary using a CLI

```shell
plutil -convert binary1 /path/to/xml.plist
```

The above **plutil -convert xml1** can be applied to the contents of a vim buffer thus allowing to properly modify the contents of a plist file that was saved in a binary format.

```vim
:%! plutil -convert xml1 /path/to/binary.plist
```

> I experienced complications in converting an XML plist file back to binary from within vim so I converted it back to binary via a shell.

[see](https://yous.be/2018/12/02/how-to-open-binary-plist-files-using-vim-plist/) for more detailed / automated process of working with binary plist files using Vim.

### Working in Command mode

**Command mode** in Vim does not use typical normal mode movement motions in Vim, however to delete the previous word under the cursor in command mode

:<kbd>control</kbd> + <kbd>w</kbd>

For more **command mode** shortcuts [see](https://stackoverflow.com/a/21207170) or,

```vim
:help ex-edit-index
```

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

<strong>Ex</strong>

To set the stynax for a **.babelrc** file

```vim
:set syntax=json
```

To write to or save a file opened in Vim or Neovim without having proper permissions, ie. super user perms

```vim
:w !sudo tee > /dev/null %
```

> For a deeper understanding of what the above command is doing [see](https://stackoverflow.com/a/7078429/708807)

To adjust the indentation of a particular line within a file

<kbd>>></kbd>

To auto indent a line in vim

<kbd>==</kbd>

To paste code from the clipboard with indentation

```vim
:set paste
```

<a id="vim-install-via-brew"></a>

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

<a id="vim-file-structure"></a>

## File Structure _General_ [🔝](#contents)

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

```vim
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

❗️ If **control+l** has been remapped the Vim command can be manually invoked with

```vim
:redraw!
```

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

<a id="vim-working-with-buffers"></a>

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

<a id="vim-working-with-autocommands"></a>

## Working with _autocommands_, ie. `autocmd` [🔝](#contents)

**Protip** when working with autocommands, and expiermenting with new features in `.vimrc` or `init.vim` make certain to enclose `autocmd!` within an `augroup` block or the `autocmd!` will be reloaded, and **NOT** flush out the previously defined `autocmd!`, thus slowing Vim & Neovim exponentially with each reload of a configuration file.

A proper way to define autocommands within a `.vimrc`

```vim
augroup customColorscheme
  " Clear the group
  autocmd!
  autocmd ColorScheme * call CustomHighlights()
augroup END
```

<a id="vim-searching-for-patterns-pt"></a>

## Searching For Patterns [_the_platinum_searcher_](https://github.com/monochromegane/the_platinum_searcher) [🔝](#contents)

To search for a pattern within all text or source code files within the current working directory

```shell
pt [mr-fancy-expression-to-search-for]
```

The above command is quite useful for finding syntax errors that are scattered through a directory structure, and the specific file / line is not specified within standard error output.

<a id="vim-working-with-cursor-color-and-shape"></a>

## Working with Cursor color and shape [🔝](#contents)

<a id="vim-working-with-splits"></a>

## Working with Splits [🔝](#contents)

Vim can create horizontal & vertical splits within a Vim session, ie. think how panes split the current window in tmux.

To create a vertical split within Vim

```vim
:vsplit
```

To create a horizontal split using a Vim command

```vim
:split
```

> The above split commands will create a split, ie. a new buffer with the file from the previous buffer in the new split.

To create a horizontal split without the previous open buffers from the prior window

```vim
:sp 0
```

> The above command will create a horizontal split with a buffer named **0** however the previously open buffer in the previos window will not be shown in the new split.  Also, a split can also be created by specifying a path to a different file.

<strong>Ex</strong>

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

> `:on` is short for `:only`

Buffers can be accessed across multiple splits. 🤘

To learn more about using splits within Vim

```vim
:h opening-window
```

<a id="working-with-italic-fonts"></a>

## Working with Italic fonts [🔝](#contents)

- First, make sure the terminal can support _italics_

```shell
echo -e "\e[3m foo \e[23m"
```

To get italic code comments working with Neovim the below line is required 🎖

```vim
highlight Comment gui=italic
```

- Credit: [**StackOverflow** _Franey's_ comment](https://stackoverflow.com/a/21077380/708807)

<a id="vim-working-with-sessions-and-views"></a>

## Working with Sessions and Views [🔝](#contents)

___TL;DR___

- session files can store the state of all open buffers and much more.
- views can store the state of code folds and cursor position within a buffer.

```vim
:h sessionoptions
```

```vim
:h viewoptions
```

<a id="vim-manually-creating-sessions-and-views"></a>

### Working with Sessions and Views _Manually Invoking_ [🔝](#contents)

To manually create a session file for the current Vim session

```vim
:mks ~/.vim/tmp/sessions/[mr-fancy-session.vim]
```

To manually load / restore from a session file

```vim
:source /path/to/[mr-fancy-session.vim
```

To manually create a view file that preserves code fold for the current session

```vim
:mkview ~/.vim/tmp/views/[mr-fancy-view.vim]
```

> If an existing `session.vim` or `view.vim` file exists use the `!` option to replace the existing file

ie.

To update a session file

```vim
:mks! ~/.vim/tmp/sessions/[mr-fancy-session.vim]
```

## Working with tags, ie. ctags and universal-ctags

To install **universal-ctags** on macOS

```shell
brew install --HEAD universal-ctags/universal-ctags/universal-ctags
```

Polluting a git repo with a tags file isn't exactly the most kosher 🐷 thang.  That said, a tags file can be generated for a git repo and stored within the **.git** directory of the repo, and should not get checked into source control, and one shouldn't have to get on their soap box 📦 to get a PR merged for updating a **.gitignore** file is a popular repo, ...pretty much a bipartisan tags file for a popular project.

To generate a tags file for a git repo and store the tags file within the **.git** directory.

```shell
cd /path/to/git/repo/root
ctags -R -f ./.git/tags .
```

For more details regarding ctags

```vim
:help tags
:help CTRL-]
```

<a id="vim-python-support"></a>

## Python Support [🔝](#contents)

<a id="vim-python-support-anaconda"></a>

### Python Support _anaconda_ [🔝](#contents)

To uninstall anaconda on macOS follow the instructions provided by the below link.
[Official _anaconda uninstall_](https://docs.anaconda.com/anaconda/install/uninstall)

<a id="vim-python-support-setup"></a>

### Python Support _Setting Up Python 2/3_ [🔝](#contents)

> 🚨 Make certain that a Homebrew or Linuxbrew python is not in the `$PATH` when trying to install a particular version of Python using `pyenv`, especially on a Linux box.

To setup different versions of Python for a particular user, use [pyenv](https://github.com/pyenv/pyenv)

> pyenv can be installed via homebrew or cloning the github repo `pyenv/pyenv`  I chose the latter because I was running into issues using the homebrew version of pyenv.

To install pyenv on macOS

```shell
git clone https://github.com/pyenv/pyenv $code/python/pyenv
```

To update the list of available pythons to install as well as pulling the latest version of **pyenv** itself

```shell
cd $PYENV_ROOT; git pull
```

To get virtualenv support with python install [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv)

```shell
git clone https://github.com/pyenv/pyenv-virtualenv $PYENV_ROOT/plugins/pyenv-virtualenv
```

Once those two packages have been installed, one can begin installing different versions of python.

> On Debian some additional packages will need to be installed in order for python 2.7.X to be installed, ie. `libbz2-dev`

To get verbose output when building python using pyenv

```shell
pyenv install -v 2.7.15
```

To setup a **virtualenv** named **py2neovim** for the `python-neovim` provider packages

```shell
pyenv virtualenv 2.7.15 py2neovim
```

To activate the **neovim2** virtual environment

```shell
pyenv activate py2neovim
```

To install the **neovim** python module for Neovim within the **neovim2** virtualenv

```shell
pip install neovim
```

To upgrade the **neovim** provider package if it just needs updating

```shell
pip install --upgrade neovim
```

To upgrade the **pip** package manager itself

```shell
pip install --upgrade pip
```

> The above command `pip install neovim` works for both neovim2 and neovim3 virtual environments.

To print the path for the python executable for the **neovim2** env

```shell
pyenv which python
```

> 🚨  when providing the path for the python executable in `init.vim` **MAKE CERTAIN** to use the full path, ie. **DO NOT** use the `$HOME` env var or else `:checkhealth` will fail.

Add the above **python** path to **init.vim**

To activate the **py2neovim** virtualenv

```shell
pyenv activate py2neovim
```

To exit out of either virtualenv

```shell
pyenv deactivate
```

To remove a virtualenv created with `pyenv` and `pyenv-virtualenv`

```shell
pyenv uninstall [name-of-virtualenv]
```

To check and see if vim is compiled with either python2 or python3 support

```shell
:version
```

> Neovim does not provide a way to compile in Python support because it is automatically compile in no matter what.

To get detailed help information about the python providers for Neovim, and the below command is worth it's weight in 🥇

```vim
:help provider-python
```

> Vim only supports python 2 or python 3, but not both at the same time.

Neovim can support both Python 2 and Python 3 at the same time.

To check and see if Neovim supports Python 3

```vim
:py3 print('hello')
```

To check and verify Python 2.x is working

```vim
:python print('hello')
```

<a id="vim-useful-links-python-support"></a>

### Useful Links Python Support [🔝](#contents)

- [blog _getting Neovim setup to work with python {2,3}_](https://sk1u.com/blog/2018/04/16/pyenv-neovim)

<a id="vim-working-with-tabs"></a>

## Working with Tabs [🔝](#contents)

> Each vim tab contains it's own unique splits. Think of a **tab** in Vim as a **window** in tmux.

To create a new tab within a Vim session

```vim
:tabnew
```

To focus on the next tab

<kbd>g</kbd>+<kbd>t</kbd>

To focus on the previous tab

<kbd>g</kbd>+<kbd>T</kbd>

To move to the next tab

<kbd>g</kbd>+<kbd>t</kbd>

To move to the previous tab

<kbd>g</kbd>+<kbd>T</kbd>

<a id="vim-working-with-wildmenu"></a>

## Working with wildmenu [🔝](#contents)

When the wildmenu is present for navigating between files and one wants to `cd` into a directory use the <kbd>↓</kbd> _down arrow_ on the keypad to go into the selected directory.

<a id="vim-working-with-netrw"></a>

## Working with `netrw` ie. file explorer [🔝](#contents)

To toggle a vertical file explorer, ie. `netrw` to left of the current buffer

```vim
:Vex
```

To create a new file within the current working directory followed by a _filename_

```vim
:e [FILENAME]
```

To create a new directory using `netrw` <kbd>d</kbd>

To rename the current highlighted directory using `netrw` <kbd>R</kbd>

To close a `netrw` buffer,

1. find the buffer number with `:ls`
2. close the buffer with `:bd[#]`, ie. `:bd42`

To rename the current buffer or file in vim / Neovim

```vim
:E
R
```

**R** is pressed in the context of the _netrw_ explorer

<a id="vim-spell-checking"></a>

## Spell Checking [🔝](#contents)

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

> The above commands must be run from **command** or **normal** mode

<a id="vim-visual-block-mode"></a>

## Visual Block Mode [🔝](#contents)

To insert into `visual block mode`

<kbd>ctrl</kbd>+<kbd>v</kbd>

Then select which lines you would like the repeated text to appear on.

Then go into `visual insert mode` with <kbd>shift</kbd>+<kbd>i</kbd>

Then type out what you want repeated and it will appear in the buffer after exiting insert mode.

When working in `visual block mode` to toggle between opposing corners when drawing a rectangular region.

<kbd>o</kbd>

<a id="vim-documentation"></a>

## Working with Documentation in Vim [🔝](#contents)

To launch the help system within nvim

```vim
:help
```

To generate documentation for installed plugins

```vim
:helptags ALL
```

<a id="nvim-profiling"></a>

## Neovim Profiling [🔝](#contents)

To record verbose startup time of Vim or Neovim into a file

```shell
nvim --startuptime /tmp/nvim.log
```

<a id="vim-plugins"></a>

## Vim & Neovim Plugins [🔝](#contents)

To print all loaded vim scripts on a separate line

```vim
:scriptnames
```

### Working with [minpac](https://github.com/k-takata/minpac) [🔝](#contents)

minpac builds on top Vim's job-control features introduced in Vim 8.

To print or view a log of messages from running `PackUpdate`

```vim
:messages
```

To remove a plugin installed with minpac

1. Remove the `call minpac#add('author/plugin-name')` from your `.vimrc`

2. Save the `.vimrc`

3. Source the file

```vim
source %
```

4. Then invoke the `clean` function from minpac

```vim
call minpac#clean()
```

> I wrote a custom minpac binding to invoke the `clean` function, see below.

```vim
:PackClean
```

Minpac stores plugins downloaded from git repositories in the following directories

```shell
$dots/editors/vim/vim/pack/minpac/start
```

or

```shell
$HOME/.vim/pack/minpac/start/
```

To generate help tag files for plugins maintained by minpac

```vim
helptags ALL
```

> When running **minpac#update()** tag files will be (re)generated.

<a id="vim-working-with-coc"></a>

### Working with [Conqure of Completion](https://github.com/neoclide/coc.nvim)

**coc** is a great Neovim plugin for managing language support for code completion.  See my **vimrc** file for how I setup **coc**.  I also installed [**denite.nvim**](https://github.com/Shougo/denite.nvim) for managing extensions installed via **coc**.

To list installed **coc** extensions using **denite**


🚨 TODO: FIXME: As of December 4, 2020 the below **denite** cmd is not working

```vim
Denite coc-extension
```

**coc** extensions can be installed, uninstalled, and toggled using **denite**

Personally I use _coc-html_, _coc-css_, _coc-json_, and _coc-tsserver_ for doing web development with Neovim.

Another way to list installed coc extensions

```shell
cat ~/.config/coc/extensions/package.json
```

Packages can me added and removed by manually editing the above **package.json** file using yarn if using denite is not preferred, or they call be installed via Neovim by running;

```vim
CocInstall [PLUGIN_NAME]
```

<strong>Ex</strong>

```vim
CocInstall coc-html coc-css coc-json
```

Another alternative way to remove a COC extension is to call **CocAction**

```vim
:call CocAction('uninstallExtension', 'EXTENSION_NAME')
```

<a id="troubleshooting-coc"></a>

#### Troubleshooting CoC

When updating Coc using the below commands

```vim
:PackClean
:PackUpdate
```

It may be required to reinstall / build Coc after the update.

```vim
:call BuildCoc()
```

🚨 If Neovim python modules have been updating in a virtualenv because `:CheckHealth` reported that they were outdated, then **Coc** will have to be reinstalled / built again.

The error message I was seeing after updating the python provider packages for Neovim was

```conf
no matching autocommands
```

<a id="vim-working-with-ale"></a>

### Working with [ALE](https://github.com/w0rp/ale) _Asynchronous Lint Engine_

ALE can operate as a linter, and a **Language Server Protocol** client

<a id="vim-working-with-fzf"></a>

### Working with `fzf` in Vim & Neovim [🔝](#contents)

___TODO___ flesh out commands that can be used with `fzf` and Vim to search for specific contents within a project, ie. the source files that comprise a project.

In the meantime, use [the_platinum_searcher](https://github.com/monochromegane/the_platinum_searcher) to search for specific _terms_ within source files, ie.

To search for a miss spelling of `PropTypes` within a React project

```shell
pt ProTypes
```

The above command will search through an entire project for _ProTypes_ and print the offending file along with the line number of the error on STDOUT.

When using <kbd>ctrl</kbd> + <kbd>p</kbd> **fzf** prints the file names realitve to the **cwd** within in Vim.

<a id="vim-working-with-vimscript"></a>

## Working with Vimscript [🔝](#contents)

To get help writing Vimscript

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
> **==#** performs case sensitive pattern matching

When writing a function in Vimscript make sure the function name begins with a captial letter.

```vim
function MrFancyFucntion()
  echo "Hey, There"
endfunction
```

<a id="vim-find-and-replace"></a>

### Find and Replace [🔝](#contents)

To replace `mr-fancy` with `mr-fancy-pants`

```vim
:s/mr-fancy/mr-fancy-pants
```

To replace ___all occurrences___ of `mr-fancy` with `mr-fancy-pants`

```vim
:s/mr-fancy/mr-fancy-pants/g
```

<a id="vim-useful-links-vimscript"></a>

### Useful Links _Vimscript_ [🔝](#contents)

- [**IBM** Scripting Vim](https://www.ibm.com/developerworks/library/l-vim-script-1/)

<a id="vim-vimscript-custom-code-folds"></a>

### Writing Custom Code Folds [🔝](#contents)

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
<kbd>z</kbd>+<kbd>shift</kbd> then <kbd>R</kbd>

To collapse all _code folds_
<kbd>z</kbd>+<kbd>shift</kbd> then <kbd>m</kbd>

<a id="vim-vimscript-useful-links-code-folds"></a>

#### Useful Links _Code Folds_ [🔝](#contents)

- [**vimcasts.org** setup custom markdown code folding expr](http://vimcasts.org/episodes/writing-a-custom-fold-expression/)
- [**YouTube** wincent](https://www.youtube.com/watch?v=oqYQ7IeDs0E&list=PLwJS-G75vM7kFO-yUkyNphxSIdbi_1NKX&index=2)
- [**stackexchange.com** code folding](https://unix.stackexchange.com/a/336537/33002)
- [learnvimscriptthehardway _Advanced Folding_](http://learnvimscriptthehardway.stevelosh.com/chapters/49.html)

<a id="vim-troubleshooting"></a>

## Troubleshooting [🔝](#contents)

If Vim or Neovim is getting sluggish when starting up, profile the start time

```shell
vim --startuptime ~/logs/nvim-boot-time.log
```

To see an example of bad or good startup time & performance

<details>
<summary>📸  ⌚︎ Profiling startup time</summary>

![Vim startup time profiling](https://i.imgur.com/QTvYCZ2.png)

</details>

<a id="vim-useful-links"></a>

## Useful Links

- [nice 👍 little write up about your 👩‍⚕️ brain on vim](http://kevinw.github.io/2010/12/15/this-is-your-brain-on-vim/)
- [**Viemo** Vim Videos](http://derekwyatt.org/vim/tutorials/)

<a id="vim-todos"></a>

## TODOs
