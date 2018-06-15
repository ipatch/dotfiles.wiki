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




## Useful Links
* [cmder.net - An alternative to command prompt](http://cmder.net/)
* [chocolatey.org - Package Manager](https://chocolatey.org/)
* [microsoft.com - Windows 10 download](https://www.microsoft.com/en-us/software-download/windows10ISO)
