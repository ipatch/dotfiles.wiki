To write to / save a file opened in nvim without having proper permissions
```vim
:w !sudo tee %
```
> see [🙈](https://superuser.com/a/785016/148584) for more info.<br />

To adjust the indentation of a particular line within a file<br />
<kbd>></kbd><kbd>></kbd>

To auto indent a line in vim<br />
<kbd>=</kbd><kbd>=</kbd>

To paste code from the clipboard with indentation
```vim
:set paste
```
## Working with tabs
To create a new tab within a session 
```vim
:tabnew
```
To go forward a tab<br />
<kbd>g</kbd><kbd>t</kbd><br />
To go backwards a tab<br />
<kbd>g</kbd><kbd>T</kbd>


To launch the help system within nvim
```
:help
```

To repeat the previous command<br />
<kbd>.</kbd>

## Plugins
### Airline
#### Useful Links
* [StackExchange - fix status bar symbols](https://vi.stackexchange.com/questions/3359/how-do-i-fix-the-status-bar-symbols-in-the-airline-plugin)

## Useful Links
* [nice 👍 little write up about your 👩‍⚕️ brain on vim](http://kevinw.github.io/2010/12/15/this-is-your-brain-on-vim/)
* [Viemo - Vim Videos](http://derekwyatt.org/vim/tutorials/)