## Contents

To install [chocolately](https://chocolatey.org/) on Windows 10 see the chocolately website.

> chocolately can be installed via `cmd.exe` or powershell.exe just make sure the `cmd.exe` is run with elevated priviliges.

To paste the above command into either powershell or cmd.exe

<kbd>alt</kbd> + <kbd>␣</kbd> + <kbd>e</kbd> + <kbd>p</kbd>


A decent window size for command prompt, ie. `cmd.exe` is

**Width** 90
**Height** 30

A decent window size for power shell is

**Width** 100
**Height** 30

## Working with PowerShell on Windows 10

To avoid the  ** `mr-fancy-script.ps1` is not digitally signed.**

```
Set-ExecutionPolicy -Scope CurrentUser Bypass
```

## Working with environment variables on Windows 10

To set an environment variable for a running terminal session and then have it clear when the session finishes in Windows 10

```
set code=C:\opt\code
```

To set the value of an environment variable permanently

```
setx code "C:\opt\code"
```

To print the value of an environment variable

```
echo %HOME%
```

```
echo %code%
```

## Working with `git` on Windows 10

> Cannot figure out how to use `git` to clone git repositories using the **git** protocol, however **https** appears to be working. 👍 

To show the settings in a user derived git configuration file

```
git config --list
```

## Working with [Cmder](http://cmder.net/)

To set an alias for `git status`

```
alias gs=git status $*
```

To set an alias for `git push`

```
alias gp=git push $*
```

To refresh "shell" / environment using **cmder**

```
refreshenv
```

> The above command is useful when changes to such things as `PATH` have been made, and the terminal does not need to closed and reopened.

## Working with Firefox

To access a locally running app, ie. a Node.js / Express app on a local port on Windows 10

1. about:config
2. search for `ports`
3. add the below setting
```
network.security.ports.banned.override
```
4. Add a list of ports, ie. 4242,3000

For more information [see](https://support.mozilla.org/en-US/questions/1083282)

## Working with networking in Windows 10

To be able to ping a Windows host on a LAN

> Open the firewall settings, and make sure firewall settings are disabled for private networks.

## Useful Links
* [cmder.net - An alternative to command prompt](http://cmder.net/)
* [chocolatey.org - Package Manager](https://chocolatey.org/)
* [microsoft.com - Windows 10 download](https://www.microsoft.com/en-us/software-download/windows10ISO)
