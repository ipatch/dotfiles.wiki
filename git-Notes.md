## GitHub.com Notes
To search for a particular file on GitHub.com
```
“tmux.conf” in:path
```
### GitHub.com Useful Links
* [performing searches on GitHub.com](https://help.github.com/articles/searching-code/)
* [hub](https://hub.github.com/)
* [GitHub - Creating project pages](https://help.github.com/articles/creating-project-pages-using-the-command-line/)

## Adding a Github .wiki as a submodule to an existing repo
To add a `.wiki` GitHub repo as submodule to the parent repo
```fish
git submodule add https://github.com/ipatch/theairportwiki.wiki.git .wiki
```

## Useful nuggets for working with git
To work with git submodules check [this](https://git-scm.com/book/en/v2/Git-Tools-Submodules) out.

## `git` clone
To clone a repository with a specified history use the `--depth` flag, ie. 50 specifies the last number of commits to be cloned into the local git repo.
```fish
git clone --depth 50 git@github.com:ipatch/dotfiles.git
```

## git branch
To create a new branch and switch to it after creating it with one command _to rule them all_
```fish
git checkout -b "mr-fancy-pants-branch"
```

To remove a link related to a submodule
```shell
git ls-files --stage | grep 160000
```
will output something similar to,
> 160000 e2b695b0432a600ff6d023ed4c9b9f3516673c7f 0	config/base16-shell
> 160000 911459645f76c7fb977520beddec2d552117e7b2 0	config/config/base16-shell
```shell
git rm --cached config/config/base16-shell
```

To test, and make sure you can properly authenticate with a git server such as github.com or bitbucket.org
```fish
ssh -T git@bitbucket.org
ssh -T git@github.com
```

### Removing checked-in files locally & remotely from source control
To remove a file from source control tracking
```fish
git rm --cached /path/to/file/to/be/removed.js
```

### Unstaging commits
To undo the currently staged commits
```fish
git reset
```

To set the `origin` URL for a git repo
```fish
git remote set-url origin git@github.com:<user_name>/<repo_name>.git
```
Example
```fish
git remote set-url origin git@github.com:ipatch/neomutt.git
```
---
### .gitignore
#### macOS
To avoid pushing the infamous 🙈 `.DS_Store` files on macOS add the below line to your `.gitignore`, [💳](https://stackoverflow.com/a/26454988/708807)
> **/.DS_Store
---
## Working with `diff` and `patch`
[A great 👌 write up for working with `diff` and `patch`](https://code.tutsplus.com/articles/10-terminal-commands-that-will-boost-your-productivity--net-14105)
The diff command can be used to update an old file against a new file.
```fish
diff originalFile newFile > changes.patch
```
To update the original file
```fish
patch originalFile changes.patch
```

## git TroubleShooting
To restore from a detached head
```fish
git checkout master
```
> Make sure to create a local branch if changes have been made.

### Useful Links 🔗
* [Changing a remote's URL in a git repo](https://help.github.com/articles/changing-a-remote-s-url/)
* [StackOverflow - Great 👌 answer for working with SVG on GitHub](https://stackoverflow.com/a/16462143/708807)
* [DigitalOcean - Setting Up a `git` server](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-private-git-server-on-a-vps)

## TODO
- [ ] add a Table on Contents to this document.