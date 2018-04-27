# Contents

- [Working with Atom](#working-with-atom)

- [Useful Links](#useful-links)
- [TODOs](#todos)

<a href="working-with-atom"></a>

## Working with Atom


<a href="atom-setup"></a>

### [Atom](http://atom.io)

To get Atom up and running üèÉ run the below commad after you have it installed<br />

```shell
apm install --packages-file /path/to/where/you/saved/packages.list
```

<p>Giving [credit](https://discuss.atom.io/t/how-to-backup-all-your-settings/15674/3) where credit is due.</p>

It can be beneficial to add a custom filetype for files ending with `.fish` to have syntax highlighting for fish functions files, and not having to manually set the file type in the lower right hand corner of the atom editor.

To accomplish the above mentioned task, open the atom preferences with <kbd>command</kbd>+<kbd>,</kbd> on macOS. Then look for a button labeled `Open Config Folder`.

Add the below lines to the `config.cson` file.

> customFileTypes:<br />
> "source.shell": [<br />
>
> > "fish"<br />
> > ]<br />

within the below block,

> core:

[Credit](https://github.com/atom/atom/issues/1718#issuecomment-162242357)

<a href="useful-links"></a>

## Useful Links

<a href="todos"></a>

## TODOs

