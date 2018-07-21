<a name="contents"></a>

## git Notes **Contents** 
- [Gotchas](#gotchas)
  - [Working with remote branches](#gotchas-working-with-remote-branches)
- [GitHub Notes](#github-notes)
  - [Working with other repos](#working-with-other-repos)
  - [GitHub Useful Links](#github-useful-links)
- [git rebase](#git-rebase)
- [git Submodules](#git-submodules)
- [git clone](#git-clone)
- [git merge](#git-merge)
- [git branch](#git-branch)
- [git pull](#git-pull)
- [git stash](#git-stash)
- [git tag](#git-tag)
- [git remote](#git-remote)
- [.gitignore](#gitignore)
- [Working with `git-crypt`](#working-with-git-crypt)
  - [`git-crypt` workflow](#git-crypt-workflow)
- [git GPG](#git-gpg)
- [Working with **git hooks**](#working-with-git-hooks)
- [Working with Identities](#working-with-identites)
- [git Troubleshooting](#git-troubleshooting)
  - [Troubleshooting GnuPG](#troubleshooting-gnupg)
- [Useful Links](#useful-links)
- [TODO](#todo)

<a href="gotchas"></a>

## Gotchas 😬 [🔝](#contents)

`git` can not expand SHELL environment variables stored in the `.gitconfig`, ie. `$HOME` will not be expanded in `.gitconfig`.

When creating folders / directories within a git repo remember there must be a file placed within the directory ie. a `.gitkeep` file in order for git to start tracking the directory.

To remove files from local & remote git repositories

```fish
git rm --cached /path/to/mr-fancy-pants
```

> Make sure to add /path/to/mr-fancy-pants to `.gitignore` after removing the cached files.

<a href="gotchas-working-with-remote-branches"></a>

### Gotchas **working with remote branches** [🔝](#contents)

🚨 make sure there is a **tracking information** setup for the branch if trying to fetch remote counterparts without merging them, ie. `git remote update` will not print any warnings or errors when run on a local branch without a remote counterpart. _true story_

To setup a remote tracking branch for the local working branch for a git project

```fish
git branch --set-upstream-to=origin/[mr-fancy-branch] [mr-fancy-local-branch]
```

> local branches generally have the same name as their remote counterparts.


<a name="github-notes"></a>

## GitHub Notes

To view the history / log of a GitHub wiki

```
https://github.com/[USER]/[REPO]/wiki/_history
```

```
https://github.com/mr-fancy-user/42/wiki/_history
```

To test and make sure OpenSSH is working properly with GitHub

```fish
ssh -T git@github.com
```

should output the below,

```
Hi ipatch! You've successfully authenticated, but GitHub does not provide shell access.
```

To search for a particular file on GitHub.com

```
“tmux.conf” in:path
```

<a href="working-with-other-repos"></a>

### Working with other repos

If local fork of a project, ie. my fork of `asdf` is several commits behind the upstream counterpart, upstream commits can be merged into the master branch of the local fork.

1. Fetch the upstream changes

```fish
git fetch upstream master
```

> The above git command will not merge remote changes into local fork.

To merge remote changes into local fork's master branch

```fish
git pull upstream master
```

2. Switch to local fork's master branch

```fish
git checkout master
```

3. Merge upstream changes into local fork's master branch

```fish
git merge upstream/master
```

To push remote changes merged into local fork from running prior `git` commands

```fish
git push origin master
```

<a name="github-useful-links"></a>

### GitHub **Useful Links**

- [performing searches on GitHub.com](https://help.github.com/articles/searching-code/)
- [hub](https://hub.github.com/)
- [GitHub - Creating project pages](https://help.github.com/articles/creating-project-pages-using-the-command-line/)
- [GitHub **Syncing a fork**](https://help.github.com/articles/syncing-a-fork/)
- [StackOverflow **push remote changes to local fork**](https://stackoverflow.com/questions/17200158)
- [Viewing a GitHub's wiki history](https://help.github.com/articles/viewing-a-wiki-s-history-of-changes/)

<a name="git-rebase"></a>

## git rebse

`git rebase` is useful for working on a forked project from GitHub, and one wants to condence all their local / remote commits to one **substantial** commit for easy PR's to the maintainers of the main repo of the locally forked project.

### Use case

You have forked a project on GitHub, and your project is ~ 35 commits ahead of it's forked counterpart.  You want to **squash** all local 35 commits into one.

To start an interactive rebase session.

```fish
git rebase -i
```

The above command will open up the `$EDITOR` and each commit can be marked with a one letter value described in the editor session, ie. `s` for squash commit.

If the ~ 35 commits have been pushed to GitHub one can push the rebase to a remote repo **if no one else is working with the remote repo**.

To **force** push a rebase to GitHub

```fish
git push origin +master
```

If the **interactive** rebase encouters issues, one will have to handle merge conflicts, usually by running `git add --all` and then running `git rebase --continue` to continue with the rebase.

To change the commit message after rebasing

```fish
git commit --amend -m "my fancy ammended commit"
```

<a name="git-submodules"></a>

## git Submodules

> When cloning a git repo that contains submodules, the submodule git repos will always clone with `detached HEAD`.  see [this](https://stackoverflow.com/a/20797186/708807)

To add a `.wiki` GitHub repo as submodule to the parent repo

```fish
git submodule add https://github.com/ipatch/theairportwiki.wiki.git .wiki
```

To remove a link related to a submodule

```shell
git ls-files --stage | grep 160000
```

Output will look something similar to,
> 160000 e2b695b0432a600ff6d023ed4c9b9f3516673c7f 0	config/base16-shell
> 160000 911459645f76c7fb977520beddec2d552117e7b2 0	config/config/base16-shell

```shell
git rm --cached config/config/base16-shell
```

To push all git repos including submodules with staged commits

```fish
git push --recurse-submodules=on-demand
```

<a name="git-clone"></a>

## git clone

To clone a repository with a specified history use the `--depth` flag, ie. 50 specifies the last number of commits to be cloned into the local git repo.

```fish
git clone --depth 50 git@github.com:ipatch/dotfiles.git
```

## git clean

To **clean** artifacts when **configuring** and **building** projects from within the git project root

```fish
git clean
```

> The above command is useful for cleaning artifacts from running the below commands

- `./configure`
- `make`

<a href="git-rm"></a>

## git rm

To remove a file from a git repository, and stop tracking the file with git

```fish
git rm mr-fancy-file.txt
```

### git rm **use case**

You have accidently pushed local files to a remote repository, and now you do not want the files on the remote repository

```fish
git rm --cached -r .
```

> The above command will remove all cached files in the working directory.

> ⚠️  Remember to update the `.gitignore` for the repo to reflect the new changes.

<a name="git-merge"></a>

## git merge

To merge two git repos with unrelated histories

```fish
git merge --allow-unrelated-histories
```

To resolve changes that can not be auto merged, use **the_platinum_searcher** along with **fish** and **sed** to search for certain patterns within the `Formula` directory

ie. to remove all lines where the first char begins with `=` and ends with `=`

```fish
for i in *.rb
  sed -i -e 's/^==$//g' $i
end
```

ie. to remove all lines that start with `>>>>>>> [followed-by-a-41-char-hash]`

```fish
for i in *.rb
  sed -i -e 's/>>>>>>>.*//g' $i
end
```

ie. to remove all occurences of `<<<<<<< HEAD`

```fish
for i in *.rb
  sed -i -e 's/<<<<<<< HEAD//g' $i
end
```

<a name="git-branch"></a>

## git branch

To create a new branch and switch to it after creating it with one command _to rule them all_

```fish
git checkout -b "mr-fancy-pants-branch"
```

To get a list of _remote_ branches for the current _git_ repo / project

```fish
git branch -r
```

> As of June 26 2018, I don't think git provides a facility to checkout all remote branches from a remote repo. 🤷  That said, the below two commands pair well 🍷 🧀  with each other.

```
git branch --all
```

```
git checkout "mr-fancy-42-remote-branch"
```

To list all branches of a git repository

```
git branch -a
```

To checkout a remote branch that presently isn't available locally

```
git co mr-fancy-42-branch/develop
```

To delete a local git branch

```fish
git branch -d mr-fancy-pants
```

To delete a remote branch

```fish
git push origin --delete mr-fancy-pants
```

To push a locally created branch to its remote counterpart

```fish
git push -u origin [mr-fancy-branch]
```

To rename a branch locally and remotely

```
git branch -m [old-branch-name] [new-branch-name]
```

### git branch Advanced Usage 🙄

To remove a reference from a local repo to a remote branch that no longer exists

```
git fetch --prune
```

> The above command will update local refs to remote counterparts

To delete all local tracking branches that don't exist on the remote

```
git branch -r | awk '{print $1}' | egrep -v -f /dev/fd/0 <(git branch -vv | grep origin) | awk '{print $1}' | xargs git branch -d
```

> The above command will need to be run bash

### git branch rename workflow

1. rename the branch locally
2. push new branch name to remote repository
2. delete old-branch locally
3. delete old-branch remotely

<a name="git-pull"></a>

## git pull

To undo a `git pull`

```fish
git reset --hard
```

<a name="git-stash"></a>

## git stash

To create a stash with a specific **name**

```
git stash save [mr-fancy-42-stash-name]
```

To blow up 💣 local changes and overwrite with the remote counterparts

```fish
git stash --include-untracked
git pull
```

To remove all local entries from the local stash

```fish
git stash clear
```

To list all local entries in the local stash

```
git stash list
```

<a name="git-tag"></a>

## git tag [🔝](#contents)

To create a git tag for a particular commit

```fish
git tag v0.1.0
```
To print / show all the tags for a git repo

```fish
git tags
```
To push git tags to a remote repo

```
git push origin master --tags
```

To checkout and work with a specific tag release of a git repository

```fish
git checkout tags/[mr-fancy-tag-name] -b [mr-fancy-branch]
```

To check out all tags for a particular repo

```fish
git fetch --all --tags
```

To delete a tag

```
git tag -d [mr-fancy-tag-name]
```

**Example**

```fish
git checkout tags/v0.0.8
```

> The above command will checkout the release v0.0.8 in a detached head state.

To verify GPG signed tag release

```
git tag --verify [v[MAJOR.MINOR.PATCH]]
```

<a href="git-tag-troubleshooting"></a>

### git tag **troubleshooting**

To delete a remote tag stored a git repository somewhere

```fish
git push --delete origin [mr-fancy-tag]
```

To delete a local tag

```fish
git tag --delete [mr-fancy-tag]
```

To make a tag point / reference a particular commit

```fish
git tag -a [mr-fancy-tag] [commit-hash-bdeb92d] -m "mr-fancy-tag-message-here"
```

To push the newly created tag to a remote repository

```fish
git push --tags origin master
```

<a name="git-remote"></a>

## git remote

To set the `origin` URL for a git repo

```fish
git remote set-url origin git@github.com:<user_name>/<repo_name>.git
```

Example

```fish
git remote set-url origin git@github.com:ipatch/neomutt.git
```

To add an additional **origin** to existing git repo

```fish
git remote set-url --add origin git@gitlab.com:truckmonth/dotfiles.git
```

To add an additional remote with a **different** name

```fish
git remote add gitlab git@gitlab.com:truckmonth/dotfiles.git
```

To add an upstream repo that Pull Requests can be set to from a local fork

```
git remote add upstream git@github.com:GitOrg/mr_fancy_42_project.git
```

To verify the new upstream repo has been added

```
git remotes
```

<a name="configuring-a-remote-fork"></a>

### configuring a remote fork

- [GitHub - Configuring a remote fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)

<a name="gitignore"></a>

## .gitignore

To see the value, ie. the file for handling `USER` specific ignores

```fish
git config --list --show-origin
```

To set a **global** ignore file for a particular user

```fish
git config --global core.excludesfile "$XDG_CONFIG_HOME/git/ignore"
```

> To get the above command to work properly on both a macOS environment and a Linux box, link the `/home` dir on macOS to the `/Users` dir, and put `/home/[username]/.config/git/ignore` in the `gitconfig` file, and everything should be kosher ✡️

### macOS

To avoid pushing the infamous 🙈 `.DS_Store` files on macOS add the below line to your `.gitignore`, [💳](https://stackoverflow.com/a/26454988/708807)
> \**/.DS_Store

<a name="diff-patch"></a>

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

<a name="working-with-git-crypt"></a>

## Working with `git-crypt`

⚠️ When working with **git-crypt** and the repo is in a **unlocked** state, my prompt, [theme-neolambda](https://github.com/ipatch/theme-neolambda) will display a dirty working tree, ie. a **+1** in the git prompt, even though there are no files that need to be added or commited.

To unlock a repo using **git-crypt**

```
git-crypt unlock
```

To lock a repo with **git-crypt**

```
git-crypt lock
```

<a name="git-crypt-workflow"></a>

### `git-crypt` workflow

1. Update `.gitattributes` to include the file that you want encrypted
**Ex**
```
mr-fancy-42-secret filter=git-crypt diff=git-crypt
```
2. Run, `git-crypt init` to update the keys for the repo, because the `.gitattributes` file was updated.
3. Copy `mr-fancy-42-secret` file to repo, and then use standard git workflow.

<a name="git-gpg"></a>

## git GPG

To restart / kickstart a **gpg-agent**

```
gpg-connect-agent reloadagent /bye
```

### Working with git and GnuPG

To set the PGP program to GnuPG within a `.gitconfig`

```fish
git config --global gpg.program gpg
```

To setup a `.gitconfig` to sign commits for a repo

```
git config commit.gpgsign true
```

> The above config line will sign all commits and not require `-S` flag when making a commit.

To setup git to sign all commits from the localhost

```
git config --global commit.gpgsign true
```

To setup GnuPG to always sign commits, and to not require a passphrase 🤞, **gpg-agent** to th rescue ⛑

> **gpg-agent** and **gpg** as of July 3 2018 share the same version, ie. **v2.2.8**

```
brew install pinentry
gpgconf --kill gpg-agent
gpg -K --keyid-format SHORT
gpg2 --gen-key
gpg2 -K --keyid-format SHORT
```

> sec rsa2048/12345678

```fish
git config --global user.signingkey 12345678
```

To sign a commit using GnuPG

```
git commit -S -m "mr fancy commit message"
```

### Setting up GitHub to work with GnuPG

#### Adding a GnuPG public key to GitHub

1. List the GnuPG keys for both public and private key pairs.

```
gpg --list-secret-keys --key-id-format LONG
```

2. Copy the GPG key ID

> sec   rsa2048/**012345678ABCDEF0** 2018-07-02 [SC]

3. Paste the output from the below command

```
gpg --armor --export 012345678ABCDEF0 | pbcopy
```

4. Then paste the contents of the clipboard into GitHub settings.

Edit `config.fish`

```fish
 set -gx GPG_TTY (tty)
```

 > iTerm2 may need to be restarted for gpg to pick up on new passphrase settings, and the passphrase may need to be entered at least once for the gpg-agent to capture the passphrase permanently.

<a name="working-with-git-hooks"></a>

## Working with git hooks

> 🚨 When  modifying or editing hooks at a `$USER` scale, I consider it a best practice to run, `git init` in the project repo in order for updates made withint the `hooks` dir to ripple down to the project repo.

<a name="working-with-identities"></a>

## Working with Identities

For a good explanatioin about working with different git `user` accounts in a `.gitconfig` see [this](https://stackoverflow.com/a/43009080/708807)

**TL;DC**

Within a git repo run

```
git identity github
```

to set the identity for a particular git project.

> Global `user.name` and `user.email` will need to be unset with this approach

<a name="git-troubleshooting"></a>

## git Troubleshooting

<a href="troubleshooting-gnupg"></a>

### Troubleshooting GnuPG with git

If a repo is showing / registering commits as **unverified** but other repos are showing **verified** compare the repo configuration files, ie. `.git/config` of the problematic repo with the working repo.  In my particular use case, my dotfiles repo had `[user]` settings contained within the `.git/config` that were making the commits for that particular repo univerified.  🤷

To print the files that were changed for a specific commit

```
git show --pretty="" --name-only [123456f]
```

> The complete git hash is not required, and only the short 7 char git hash is required, however if one can supply 41 char hex sequence that is preferred. 👍

To troubleshoot the below error messages

```
gpg: WARNING: server 'gpg-agent' is older than us (2.1.18 < 2.2.8)
gpg: Note: Outdated servers may lack important security fixes.
gpg: Note: Use the command "gpgconf --kill all" to restart them.
```

To restart an outdated gpg service

```
gpgconf --kill all
```

### Troubleshooting forking, ie. pushing / pull local with remote and upstreams

To fix the dreaded **This branch is 12800 commits ahead of MrFancyRepo:master**

![branch-ahead](https://i.imgur.com/mKNoqKs.png)

1. Pull upstream changes

```fish
git reset --hard upstream/master
```

To sync a local origin with it's upstream counterpart

```fish
git remote update
git reset --hard upstream master --
git push -f origin master
```

2. Push local upstream changes to remote origin

```fish
git push -f origin master
```

To fix `error: insufficient permission for adding an object to repository database .git/objects`

1. `cd /path/to/repo.git`
2. `chgrp -R groupname .`
3. `chmod -R g+rwX .`
4. `find . -type d -exec chmod g+s '{}' +`

To fix `(shallow update not allowed)`

```fish
git fetch --unshallow
```

git fatal The current branch master has multiple upstream branches, refusing to push

```fish
git config remote.origin.push HEAD
```

To restore from a detached head

```fish
git checkout master
```

> Make sure to create a local branch if changes have been made.

To remove a file from source control tracking

```fish
git rm --cached /path/to/file/to/be/removed.js
```

To test, and make sure you can properly authenticate with a git server such as github.com or bitbucket.org

```fish
ssh -T git@bitbucket.org
ssh -T git@github.com
```

To undo the currently staged commits

```fish
git reset
```

<!-- END troubleshooting -->

<a name="useful-links"></a>

## Useful Links 🔗
- [git-scm.com - working with submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [Changing a remote's URL in a git repo](https://help.github.com/articles/changing-a-remote-s-url/)
- [StackOverflow - Great 👌 answer for working with SVG on GitHub](https://stackoverflow.com/a/16462143/708807)
- [DigitalOcean - Setting Up a `git` server](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-private-git-server-on-a-vps)
- [StackOverflow - **git mergetool**](https://stackoverflow.com/a/163659/708807)

<a name="todos"></a>

## TODOs
- [x] ~~add a Table on Contents to this document.~~
- [x] ~~figure out how to work with submodules, ie. `add`, `commit`, `push`~~
- [ ] add a `git lzy` ie. a **git lazy** command to inclusively **add** **commit** and **push** all changes in all repos, submodules included.
