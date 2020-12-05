
<!-- hacky way to get pseudo code folding tmp working witn vim, add empty heading -->

##

<details open>
<summary><strong>Contents for Linux & macOS Administration Notes</strong></summary><a id="contents"></a>
  <details>
    <summary><a href="#nix-bsd-macos-universal-tooling">*nix, BSD, & macOS <strong>Universal Tooling</strong></a></summary>
    <ul>
      <li><a href="#universal-backing-up-with-rsync">Backing up with rsync</a>
      <ul>
        <li><a href="#universal-rsync-backup-root-partition">Backing up a root partition using rsync</a>
        <li><a href="#useful-rsync-flags">Useful <code>rsync</code> flags</a>
        <li><a href="#useful-rsync-commands">Useful <code>rsync</code> commands</a>
        <li><a href="#useful-links-rsync">Useful Links rsync</a>
      </ul>
      <li><a href="#security">Security</a>
      <li><a href="#working-with-find">Working with <code>find</code></a>
        <ul>
          <li><a href="#useful-examples-using-find">Useful Examples using <code>find</code>command</a></li>
          <li><a href="#useful-links-find">Useful Links find</a></li>
        </ul>
      </li>
      <li><a href="#working-with-grep">Working with <code>grep</code></a>
        <ul>
          <li><a href="#grep-gotchas"><code>grep</code> Gotchas</a></li>
        </ul>
      </li>
      <li><a href="#working-with-gnu-sed">Working with GNU Sed</a></li>
      <li><a href="#working-with-gnu-core-utilities">Working with GNU Core Utilities</a></li>
      <ul>
        <li><a href="#working-with-gnu-core-utilities-split">Working with GNU Core Utilites split</a></li>
      </ul>
      <li><a href="#working-with-tree">Working with <code>tree</code> </a>
      <li><a href="#working-with-du">Working with <code>du</code> </a>
      <li><a href="#working-with-df">Working with <code>df</code> </a>
      <ul>
        <li><a href="#working-with-df-on-macos">Working with df on macOS</a></li>
      </ul>
      <li><a href="#working-with-the-watch">Working with the <code>watch</code></a></li>
      <li><a href="#legacy-communication">Legacy Communication</a></li>
      <li><a href="#working-with-different-search-utilities">Working with different search utilities</a>
      <ul>
        <li><a href="#using-mdfind">Using mdfind</a></li>
        <li><a href="#using-gnu-find">Using GNU find</a></li>
        <li><a href="#using-bsd-locate">Using BSD locate</a></li>
        <li><a href="#using-gnu-locate">Using GNU locate</a></li>
        <li><a href="#using-the-platinum-searcher">Using the_platinum_searcher <code>pt</code></a></li>
        <li><a href="#using-ripgrep">Using ripgrep</a></li>
      </ul>
      <li><a href="#working-with-x11">Working with X11</a></li>
      <ul>
        <li><a href="#working-with-x11-on-macos">Working with X11 on macOS</a></li>
      </ul>
      <li><a href="#working-with-networking">Working with networking</a></li>
    </ul>
  </details>
<details open>
<summary><a href="#useful-links">Useful Links</a></summary>
</details>
<details open>
<summary><a href="#todos">TODOs</a></summary>
</details>
</details>

##

<div align="center">

> 💡 All **macOS** & **Linux** related notes  once contained within this doc have been migrated to their own respected documents. 
</div>

- ⌘ [**macos administration Notes**](macos-administration-Notes) 
- 🐧 [**linux administration Notes**](linux-administration-Notes)


<a id="nix-bsd-macos-universal-tooling"></a>

## *nix, BSD, & macOS Universal Tooling [🔝](#contents)

> The concepts outlined in this section should be applicable to most if not all modern OS's derived from a UNIX platform.

<a id="universal-backing-up-with-rsync"></a>

### Backing up with rsync [🔝](#contents)

To display a progress meter when transferring a file to a remote box, use `rsync` and not `scp`

```shell
rsync -e "ssh -p4242" --info=progress2 /path/to/mr-fancy.txt remote:/path/to/
```

> One of the many benefits of backing up with `rsync` is that it performs incremental backups by default, so it should not recopy files if they have already been backed up.

<a id="universal-rsync-backup-root-partition"></a>

#### Backing up a root partition using rsync [🔝](#contents)

> The below write up will demonstrate how to backup an SD card that contains Raspbian on it.

To perform a full system backup of a root file system using **rsync**

```shell
rsync -aAXh --exclude=/path/to/rsync-exclude-file --info=progress2 /path/to/source/directory/or/file /path/to/destination/directory/or/file
```

To restore from an **rsync** backup reverse the **source** and **destination** paths.

A typical rsync excludes file, ie. **rsync-excludes**  will contain

```conf
/.fseventsd/*
/boot/*
/dev/*
/lib/modules/*
/media/*
/mnt/*
/proc/*
/run/*
/sys/*
/tmp/*
/var/log/*
/lost+found
/etc/fstab
/etc/mtab
/etc/modules
/etc/network/interfaces
```

<a id="rsync-backup-across-lan"></a>

### rsync > Backing up across a network, ie. LAN

**rsync** is useful for backing up files and folders across a network attached disk, ie. a large mass storage device attached to a Raspberry Pi on a LAN.  However, there are some gotchas to be aware of.

1. I did not get any decent results using NFS for whatever reason, I was averaging ~ 30KB transfer speeds from my MBP to ext USB device attached to a rpi.
2. NFS is kind of a PITA to get setup and going.
3. Installing **sshfs** on a local box, ie. my MBP is far less painless then setting up NFS.
  - make sure that the local **$USER** and **GROUP** exist on both the _local_ and _remote_ systems along with having the same **UID** and **GID** for best results.
  - even though there is a **pi** user on the stock Raspbian OS, I'd suggest creating a new user that has the same name and GID as on the local box (my MBP).

After all the above criteria has been met, then one can mount the mass storage device attached to the pi using the newly created credentials. If all goes well the **rsync** files should match the local **UID** and **GID** (my MBP) and the files contained on the USB ext drive (mass storage device) should have the same **UID** and **GID**

❗️ As far as I can tell, any non root user can mount the USB device / filesystem / partition on the pi and as long as the local user **sshfs**'s the remote filesystem using the same remote / local credentials all should be good.

❗️ If the remote filesystem is mounted using **sshfs** such as,

```shell
sshfs pi@hostname.local:/remote/mnt/point /local/mnt/point
```

then issues could arise where when **rsync**ing file to the remote filesystem will the **UID** of the **pi** user, ie. **NOT HOT DOG 🌭**

<a id="useful-rsync-flags"></a>

#### Useful `rsync` flags [🔝](#contents)

- `-a`, `--archive` archive mode; files should be archived, meaning most characteristics are preserved

> the `-a` flag implies `--recursive` and also implies `--links`.

- `-A`, `--acls` preserve ACLs and update the destination ACLs with the source ACLs.

- `--exclude` exclude the directories contained within curly braces.

- `--info=[FLAGS]` control over the output rsync displays to **STDOUT**.
  - `--info=help` to display a list of flags that can be used with `--info`.
    - **Ex** `--info=progress2`

- `-h`, `--human-readable` print output in friendly human-readable format.

- `-l`, `--links` symlinks are recreated on the destination.

- `--no-i-r`, `--no-inc-recurssive` disable incremental recursion

- `-P`, `--partial --progress` keeps partially transferred files

- `-r`, `--recursive` to recurse into directories

- `-S`, `--sparse` handle sparse files efficiently, ie. this is useful when backing up files such as Docker images or virtual hard disks for emulators such as QEMU.

- `--stats` record a verbose set of statistics of the file transfer.

- `-X` update the destination with extended attributes to be the same as the source.

- `-x`, `--one-file-system` prohibits `rsync` from going beyond the local file system.

- `-u`, `--update` update destination file with source files if the destination file already exists.

- `--delete-excluded` removes files from destination that no longer exist on the source.  This is flag is useful when running into the below error message when running **rsync**

```conf
cannot delete non-empty directory:
```

<a id="useful-rsync-commands"></a>

#### Useful `rsync` commands [🔝](#contents)

**dat new new new** rsync command

```shell
rsync \
...
--filter 'protect /path/to/dir/to/not/delete/but/add/new/files'
/path/to/src
/path/to/destination/
```

To backup a file or dir without preserving **UID** and **GID**

```shell
rsync -a --no-o --no-g /path/to/local/dir /path/to/backup/
```

To backup a directory of files from a local disk to an external volume on macOS

```shell
rsync \
--archive \
--acls \
--info=progress2 \
--human-readable \
--stats  \
--update \
-X \
--one-file-system \
--sparse \
--delete \
--delete-excluded \
--exclude-from=/path/to/rsync-excludes-file \
/path/to/src \
/Volumes/external-disk/path/to/bkp/dir/
```

> The above command should create a 1:1 backup the source directory to destination volume, and also delete files on the destination that are no longer present on the source, and should also update file attributes and files in modifications have occurred since last backup.

A useful command that can compliment the above rsync command when backing up files is using the **watch** command.

> There may be a yarn / NPM package that installs a `watch` binary that can conflict with the `watch` command installed by **brew** that is located in `/usr/local/bin`, so the **watch** package may need to be relinked, or specify the absolute path to **watch**

```shell
/usr/local/Cellar/watch/3.3.15/bin/watch
```

##### Complimentary `watch` commands

```shell
watch -n 1 -d 'du -hs ~/path/of/dir/to/watch
echo "the below two cmds not hotdog recently"
watch -d -n1 -c -x du -hs /path/to/bkup/dir/to/watch/
watch -d -n1 -c -x du -s /path/to/bkup/dir/to/watch/
```

To copy files using **rsync** and **ssh** across a network

```shell
rsync -avz \
-e "ssh -o StrictHostKeyChecking=no \
-o UserKnowHostsFile=/devnull" \
--progress [user]@[hostname.local]:/path/to/remote/file_or_directory /path/to/local/file_or_directory
```

> The above command will copy a remote file or directory using ssh authorization and using rsync for the copying / transfer process, and copy a remote file from a remote box on the local network to the computer that the rsync command was issued from.

To do a simple file / directory transfer using **rsync** and have it display a progress bar for each file transferred

```shell
rsync -ah --progress /path/to/src/file_or_dir[/] /path/to/dest/file_or_dir
```

> The above command is useful for displaying a progress bar when copying large files or directories.

##### rsync > Copying large files over a network or between filesystems

There are times were extremely large files need to be copied across filesystems and if the rsync command does not complete or fails for whatever reason it's useful to how to resume a failed rsync operation.

To start a rsync operation that can be resumed

```shell
rsync -ah --partial --info=progress2 /path/to/lrg/src/file /path/to/lrg/dest/file
```

If the above rsync operation fails / stops for whatever reason run the below command to **resume**

```shell
rsync -ah --append-verify --info=progress2 /path/to/lrg/src/file /path/to/lrg/dest/file
```

> If **screen** or **tmux** is installed on the box running the rsync commands run the **rsync** command within **tmux** so one can logout or exit the current terminal / shell session and bring the job back to the foreground at a later date.

> ❗️ If a rsync job is started in the foreground and not within a terminal multiplexer the job can be suspended and moved to the background, however if the job is disowned then there is not an easy way to associate the disowned job back with the $USER who started the job and the rsync command will more than like fail for reasons I do not yet know.  All that said **run** rsync within a terminal multiplexer to avoid this nonsense.

<a id="useful-links-rsync"></a>

#### Useful Links _rsync_ [🔝](#contents)

- [**wiki.archlinux** rsync](https://wiki.archlinux.org/index.php/Rsync)
- [Using `rsync` a la Apple Time Machine](https://blog.interlinked.org/tutorials/rsync_time_machine.html)

<a id="universal-tooling-security"></a>

### Security [🔝](#contents)

To calculate the **SHA1** of a file

```shell
sha1sum /path/to/file.tar.bz
```

<a id="working-with-find"></a>

### Working with find [🔝](#contents)

A quick and dirty way to delete all files and folders within the _PWD_ and all sub directories using `ls` and `xargs`

💡 ***Note*** fish shell requires escaping the wildcard `*` with a _backslash_ `\`

```shell
ls --hide=\*.[ext] | xargs rm -rf

echo "the above cmd will delete all files and folders within the $PWD execpt the specified file extension"
```

To find / search for particular information on a topic through the system man pages, ie. `editor`

```shell
apropos editor
```

> `apropos` searches man pages reading the description for a particular program and then printing it to STDOUT within the terminal.

To find all regular files related to a particular search query

```shell
find / -iname "*silverlight*" -type f 2>/dev/null
```

> The above command will perform a case insensitive search of all files on the local system with the text **silverlight** contained anywhere within a file name, and suppress any errors to STDOUT, ie. the dreaded _permission denied errors_ and what not.

To delete all files within a particular folder / directory and preserve the folder / directory itself.

```shell
find . -path ['*/mr_fancy_pants_dir/*'] -delete
```

A practical example

```shell
find . -path '*/node_modules/*' -delete
```

will delete all files and directories within the `node_modules` directory.

To find all directories on a file system with a particular name

```shell
find / -type d -name "mr-fancy-dir" -ls
```

To find all directories on a local file system with the word `.kext` in the directory name

```shell
find / -type d -name "*.kext"
```

To find all binary / executable files along with shell scripts within a specified directory

```shell
find /opt/code -executable -type f
```

To set the executable bit for all binary files within a specified directory

```shell
find /opt/code -executable -type f -exec chmod a+x {} \;
```

> VirtualBox stores its custom kernel extensions within,

```conf
/Library/Application Support/VirtualBox/
```

To find all regular files with a specific criteria on a system using `find`

```shell
find / -name '[mr-fancy-pants]' -type f
```

To replace all spaces <kbd>␣</kbd> with a hyphen `-` for files and directories

```shell
find -name "* *" -print0 | sort -rz | \
while read -d $'\0' f; do mv -v "$f" "$(dirname "$f")/$(basename "${f// /_}")"; done
```

> The above command needs be run with a **POSIX** shell, ie. bash or zsh

To change permissions of files and **not** folders recursively

```shell
find . -name '*.jpg' -type f | xargs chmod -x
```

To **count** the total number of files and directories within a path

```shell
find /path/to/directory -type f | wc -l
```

> The above command will output the total count of the files and directories within the path specified.  An alternative, but much more verbose solution is to use the **tree** command with the **a** flag. Personally, 🙋‍♂️ I would not recommend this solution.

<a id="useful-examples-using-find"></a>

### Useful Examples using `find` command [🔝](#contents)

To find all **.DS_Store** files on a file sytem without printing errors to **STDERR**

```shell
find / 2>/dev/null -type f -name ".DS_Store"
```

> The above command will redirect all error output ie. **Permission denied** messages to **/dev/null** and NOT to the screen or console, thus making **STDOUT** more terse.

<a id="useful-links-find"></a>

#### Useful Links find [🔝](#contents)

- [superuser.com **question**](https://superuser.com/questions/1299649)
- [cyberciti.biz **using find**](https://www.cyberciti.biz/faq/howto-find-a-directory-linux-command/)
- [GitHub.com **fd** an alt find utility written in Rust ⚙️](https://github.com/sharkdp/fd)

<a id="working-with-grep"></a>

### Working with grep [🔝](#contents)

To search for expression from STDOUT, ie. searching for **nerd** and **plex** from the output of `fc-list` on macOS

```shell
grep -iP '^(?=.*nerd)(?=.*plex)'
```

To invert the matching using grep

```shell
grep -v
```

To search for a pattern within all text files through a directory and sub directories.

```shell
grep -r [mr-fancy-search-pattern] .
```

To recursively search for a pattern in all text files, ie. source code files within the current directory

```shell
grep -rnw '/path/to/mr/fancy/dir' -e 'mr-fancy-pattern'
grep -rnw . -e 'mrs-fancy-pattern'
```

**-r** search recursively through sub directories
**-n** print the line number for returned results
**-w** match whole word

To search and print all markdown documents recursively for the word **linux**

```shell
find . -name "*.md" | xargs grep -i "linux"
```

<a id="grep-gotchas"></a>

#### `grep` Gotchas [🔝](#contents)

When searching for the phrase **set showmode** grep will not return any results because the search string will explicitly search for **set showmode** even though the config line within the `.vimrc` is **set noshowmode**

<a id="working-with-gnu-sed"></a>

### Working with GNU sed [🔝](#contents)

To iterate over all files in a directory and search for a pattern and remove all occurrences of the pattern within the files.

```shell
for i in *.rb
  sed -i -e 's/<<<<<<< HEAD//g' $i
end
```

> The above command will remove all occurances of `<<<<<<< HEAD` within all the files defined in the `for` loop.

To verify the pattern has been erased

```shell
pt "<<<<<<< HEAD"
```

#### GNU sed > Useful Links

- To see how I used GNU sed to process entries in my **$PATH** environment variable for fish shell, [**see**](https://github.com/fish-shell/fish-shell/issues/2639#issuecomment-524386561)

<a id="working-with-gnu-coreutils"></a>

### Working with GNU Core Utilities [🔝](#contents)

<a id="working-with-gnu-coreutils-dd"></a>

#### Working with GNU Core Utilties `dd` [🔝](#contents)

**dd** provided by GNU Core Utitlies can be used to backup an entire partition to a file if needed.  For my particular use case I used **dd** provided by GNU Core Utilities on macOS installed via brew to install GNU Core Utilities which provides its variant of the **dd** command.

To backup an entire partition on macOS using **dd**

```shell
dd if=/dev/disk[NUM]s[PARTITION] of=./path/backedup.img status=progress bs=512 conv=noerror
```

The above command can take quite a bit of time if the partition is a large size, ie. > 100GB or more.  Also, if using **dd** on macOS, Apple provides **diskutil** which is a CLI program for working with disks, partitions, and file systems.

To find the block size of a file system, which is useful for running the above **dd** command to backup a partition for a disk on macOS **diskutil** can be used.

```shell
diskutil info /dev/disk[NUM]
```

To create zero'd out file using **dd** which can be formatted using a file system such as ext2, ext3, ext4, or even HFS.

```shell
dd if=/dev/zero of=./path/to/zero.file bs=1024 count=1024000
```

> The above command will create ~ 1GB file filled with zeros.

<a id="working-with-gnu-core-utilities-split"></a>

#### Working with GNU Core Utitilites split [🔝](#contents)

To split a large file on a system that has **split** installed which is like 💁 99.9% all *nix systems.

```shell
split -b [SIZE_OF_SPLIT_FILE] "/path/to/large_file.ext" "/path/to/split_files.ext."
```

To join the split files back together

```shell
cat /path/to/split_files.ext.\* > /path/to/large_file.join.ext
```

To flash broken symlinks on macOS, GNU Core Utilities will need be installed, and setup for the shell environment.

<details>
<summary>Flash broken symlink with GNU Core Utilities</summary>

![Flash broken symlink](https://i.imgur.com/bHyPtez.gif)

</details>

```shell
brew install coreutils
```

Out of the box macOS supports `$LSCOLORS`

To configure BSD based `$LSCOLORS` online, [see](https://geoff.greer.fm/lscolors/)

Core Utilities uses a user directive for `$LS_COLORS` that is generated by running the `dircolors` command provided by Core Utilities.

<a id="working-with-tree"></a>

### Working with tree [🔝](#contents)

The **tree** command can be used to list a hierarchical structure of a directory(ies) and it's files.

The command I use to generate file structure for this git project / repo and the accompanying submodules, I run the below,

```shell
tree -a -I "tmux_resurrect_*|.git|undo|swap|target|tmp|*.pyc|*.vader|tests|.vscode|.netrwhist|*.weechatlog|*.gpg"
```

<a id="working-with-du"></a>

### Working with du [🔝](#contents)

To display the to 10 largest files and directories within a given directory

```shell
\du -a $HOME | sort -n -r | head -n 10
```

> Applying the `-h` flag jacks 💪 shit up

To get a recursive size of a directory and all files and directories within that directory

```shell
du -sh /path/to/mr-fancy-dir
```

> The above command should output a single line and **not** the typical du output shit.

<a id="working-with-df"></a>

### Working with `df`

<a id="working-with-df-on-macos"></a>

#### Working with `df` _display free disk space_ on macOS

macOS can perform some heavy caching of files, ie. **Spotlight.app** indexes and what not, ie. local library caches for applications, `~/Library/Caches`  That said, rebuilding the spotlight index from time to time can free up a substantial amount of disk space. Also, note that **df** uses a different blocksize than does **Finder.app** and **Disk Utility.app**

<strong>Example</strong>

##### Finder.app

![Finder.app-free-space](https://i.imgur.com/9HSCIXwm.png)

##### `df -h`

![df](https://i.imgur.com/6rYlZId.png)

To compare the `df -k` to the free space calculated from **Finder.app** multiply the _Available_ free space, ie. in my case 572163364 by 1024 _the side of a 1K block_ which is what **Finder.app** **Disk Utility.app** appear to be using.

```math
572163364 * 1024  = 585895284736
```

Convert 585895284736 to Gigabyte notation

```math
585895284736 ÷ 1,073,741,824 = Gigabytes ~ 545.65GB
```

##### Understanding _purgeable_ space on macOS

When Apple released macOS 10.13 and the APFS file system for High Sierra, APFS file systems take local snapshots of the local file system, ie. the internal disk that is running macOS.  That said if a large file or directory is deleted **df** will not be able to reflect the new changes to file system because macOS can take a snapshot of the large deletion and supposedly recover the deleted files in a _Recovery Mode_.  These local snapshots features are coupled with **Time Machine.app** ie. **tmutil** which allows several sub commands for working with localsnapshots.  However, presently I can not figure out how to permenently disable local snapshots on a APFS volume.

For a visual understanding of what I am describing, click [here](https://imgur.com/a/h8EhP9Q)


- [x] ~~figure out where the 40GB of discrepency space is coming from~~

<a id="working-with-watch"></a>

### Working with the `watch` command [🔝](#contents)

To continously monitor a directory for file changes, ie. display the newest files at the top of the listing while continously listing results in real time.

```shell
watch -n 1 -d 'ls -lt /dev'
```

> The above command is useful for monitoring when devices are connected / added to a system.

<a id="legacy-communcation"></a>

### Legacy communication [🔝](#contents)

To write a message to another user on the system

```shell
write <user>
My friendly message 8)
EOF
```

<a id="working-with-different-search-utilities"></a>

### Working with different search utilities [🔝](#contents)

<a id="searching-for-files-in-a-directory-with-a-specific-file-extension"></a>

#### Searching for files in a directory with a specific file extension [🔝](#contents)

<a id="using-mdfind"></a>

##### Using mdfind

To search for all files in **/opt/Code/dotfiles** with a **fish** extension using one of the below search tools, and print an integer of all files contained within the search.

> **mdfind** is a CLI utility that interfaces with **Spotlight**, ie. macOS search

```shell
mdfind -onlyin /opt/Code/dotfiles -name .fish -count
```

> The above command can report false positives, ie. a file with the name of `mr-fancy.fish=`

<a id="using-gnu-find"></a>

##### Using GNU `find` [🔝](#contents)

```shell
find -name "*.fish" | wc -l
```

###### Useful `find` commands

To change permissions for a type of file or directory recursively throughout a directory, ie. useful when working with rsync to backup directories.

```shell
find /Users/mr-fancy-42 -type d -exec chmod g+wrx {} +
find /Users/mr-fancy-42 -type f -exec chmod g+wr {} +
```

The above command will modify files and dirs for the user **mr-fancy-42** to allow users in the same group to read, write, and execute files and dirs within **mr-fancy-42**'s $HOME dir.

<a id="using-bsd-locate"></a>

##### Using BSD locate [🔝](#contents)

```shell
sudo /usr/libexec/locate.updatedb
locate '/opt/Code/dotfiles/**.fish' | wc -l
```

To update the native locate database on macOS

```shell
sudo /usr/libexec/locate.updatedb
```

<a id="using-gnu-locate"></a>

##### Using GNU locate [🔝](#contents)

```shell
/usr/local/bin/locate --version
```

> GNU locate allows specifying a path to a database file that can be queried from the CLI, also GNU locate supports using the `$LOCATE_PATH` env var.  However, the macOS version of BSD locate DB, ie. **/var/db/locate.database** is **NOT** compatible with the version of GNU locate installed by brew.

To create or update the **locate** database using **updatedb** provided by GNU **locate**

```shell
sudo /usr/local/bin/updatedb --localpaths='/' --output='/path/to/gnu-locate-database-file'
```

> The database file will be created by the super user on the system,

To search for all files with a **fish** extension using GNU **locate**

```shell
/usr/local/bin/locate -c '/opt/Code/dotfiles/*ME.md' --database=/path/to/gnu-locate-database-file
```

<a id="using-the-platinum-searcher"></a>

##### Using the_platinum_searcher `pt` [🔝](#contents)

```shell
TODO
```

<a id="using-ripgrep"></a>

##### Using ripgrep `rg` [🔝](#contents)

To search for a specific _PATTERN_ within a specific file

```shell
rg PATTERN file
```

- [**github** ripgrep user guide](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md)

**Example**

```shell
rg rails Gemfile
```

```shell
TODO
```

<a id="working-with-x11"></a>

### Working with X11

General notes about working with X11 and X11 forwarding in a client / server model

- the X11 server is running on the local machine
- the X11 app is the client

So when connecting to a remote linux box with X11 forwarding setup and opening an app such as **xeyes** the app is considered a client of the linux box, but the X11 server on the local box _macOS_ is running the client app.

#### X11 / x11 forwarding

On a recent VPS i setup, i ran into difficulty with X11 forwarding from macos to debian _buster_ **TL;DR** ended up add the below entry to `/etc/hosts` on the VPS

```shell
127.0.0.1 localhost
```

Adding the above entry to the `/etc/hosts` allowed my X11 forwarding agent to properly work with the `DISPLAY` environment variable specifically the **localhost** address.

**Side Note** Debian based distros are configured to use **127.0.1.1** as localhost, and do not come preconfigured to work with **127.0.0.1** as localhost.

X11 forwarding was tested by launching the `xeyes` application after logging into the remote server using ssh. I commented on the following [stackexchange answer &nearr;](https://superuser.com/a/443175/148584)

<a id="working-with-x11-on-macos"></a>

#### Working with X11 on macOS

To print a list of available resolutions supported by X11

```shell
xrandr
```

To print the dots per inch, ie. **DPI**

```shell
xdpyinfo | grep -i resolution
```

To print the current keymap table

```shell
xmodmap -pke
```

To print the current keyboard layout configuration

```shell
setxkbmap -query
```

<a id="working with networking"></a>

### Working with Networking

To print a process ID related to a networking port

```shell
lsof -n -i :[PORT_NUM] | grep LISTEN
```

#### mounting network drives from a cli on macos

<a id="mounting-network-drive-macos"></a>

- [stackexchange / why smbfs are mounted with executable bit set](https://unix.stackexchange.com/questions/103415/why-are-files-in-a-smbfs-mounted-share-created-with-executable-bit-set)

#### HOSTS files

<a id="hosts-files"></a>

Most if not all UNIX derivatives, ie. Linux, BSD's macOS support editing a **hosts** file, even Microsoft Windows supports a **hosts** file.

The hosts file on macOS is

```conf
/etc/hosts
```

and entries can be added to quickly navigate to a particular host on a intranet / LAN for experimenting with different services, ie. a web server and what not. A sample entry in **/etc/hosts** would look like the following.

```conf
10.0.1.42 the-meaning-of-life.exp # Local IP address domain name
```

Microsoft Windows based OSes have **hosts** file at

```conf
C:\WINDOWS\SYSTEM32\DRIVERS\ETC\HOSTS
```

#### Working with OpenSSH

<a id="working-with-openssh"></a>

To suppress verbose output when logging into a OpenSSH server that is running on a GNU+Linux box, add a **.hushlogin** file in the $USER $HOME directory.

##### openssh/troubleshooting

<a id="openssh-tshoot"></a>

🚨 easiest way to troubleshoot **ssh** and **sshd** related issues is start a **sshd** server on a arbitrary port, ie. 2222 for test purposes, and use the `-d` **debug** flag when starting the server,

```shell
 /usr/sbin/sshd -d -p 2222
```

For my particular use case on getting public key auth working on iOS 9.3.5 the user **mobile** `$HOME` directory was group writeable which was preventing _public key_ / _passwordless_ login from working, no matter how many `ssh -vvvvvvvvv` i put in the command the was not a good diagnostic msg to let me know what the error was until started **sshd** in the foreground with debug mode enabled. **sshd** gave me the following output message when trying to login with public key

```
Authentication refused: bad ownership or modes for directory /private/var/mobile
```

After reading that message, and changing `/var/mobile` to **755** with `chmod` public key / passwordless login was working with `ssh` ✧*｡٩(ˊᗜˋ*)و✧*｡

<a id="networking-tshooting"></a>

#### Troubleshooting Networking related issues

A fix for the below error message

```conf
sudo: unable to resolve host [NAME_OF_HOST]
```

There is no entry in the `/etc/hosts` file that corresponds to the name in `/etc/hostname`. [see](https://askubuntu.com/a/59517/134740) for more info.

<a id="working-with-man-and-man-pages"></a>

### Working with `man` and man pages

To print a list of paths that will be searched for man pages

```shell
manpath
```

<a id="working-with-man-pages-on-macos"></a>

#### Working with man pages on macOS

To print a list of directories that can be searched for man pages

```shell
man -d man
```

To print the directory where `man` would look for the MANPATH for a binary

```shell
man -d
```

<a id="my-man-page-breathrough"></a>

##### My `man` page breakthrough

On macOS if binaries, ie. `rvm`, `who`, and `mv` etc etc, are contained within a `bin` directory, then if a sibling level `man` directory exists macOS will be able to find the accompanying man page that corresponds to the command.

```conf
./
bin/
man/
```

The parent paths aren't important, and editing of system level files contained with the `/etc` is not required.

<a id="working-with-gnu-coreutils-on-macos"></a>

##### Working with GNU Coreutils on macOS

If GNU Coreutils are installed with default names on macOS the binaries are located within

```conf
$brew_prefix/Cellar/coreutils/[MAJOR.MINOR]/libexec/gnubin
$brew_prefix/Cellar/coreutils/[MAJOR.MINOR]/libexec/gnuman
```

Copy the **gnubin** and **gnuman** to **bin** and **man** within the same **libexec** directory.

```shell
cd $brew_prefix/Cellar/coreutils/[MAJOR.MINOR]/libexec
ln -sf ./gnubin ./bin
ln -sf ./gnuman ./man
```

After the above directories have been copied the **man** command should be able to read the accomponying man pages for the commands.

<a id="working-with-compressed-files"></a>

### Working with compressed files

To extract a password protected file

```shell
unzip -p 4242 /path/to/file.zip
```

If the below error occurs when trying to extract a zip file

```shell
unsupported compression method 99
```

```shell
7z x -p 4242 /path/to/file.zip
```

<a id="all-useful-links"></a>

## All Useful Links [🔝](#contents)

- [DigitalOcean - Setting up a LEMP stack](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-12-04)
- [DigitalOcean - How to install an SSL cert](https://www.digitalocean.com/community/tutorials/how-to-install-an-ssl-certificate-from-a-commercial-certificate-authority)
- [linuxjourney.com - A pleasant site for learning Linux](https://linuxjourney.com/)

<a id="todos"></a>

## TODOs [🔝](#contents)

- [x] ~~~Add Table of Contents to this document.~~~
