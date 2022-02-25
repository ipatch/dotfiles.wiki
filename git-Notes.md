<a id="contents"></a>

## Contents

- [Gotchas](#git-gotchas)
- [Working with remote branches](#git-gotchas-working-with-remote-branches)
- [GitHub Notes](#git-github-notes)
- [Working with other repos](#git-working-with-other-repos)
- [GitHub Useful Links](#git-github-useful-links)
- [git Submodules](#git-submodules)

### Contents / Sub commands

- [git rebase](#git-rebase)
- [git reset](#git-reset)
- [git clone](#git-clone)
  - [Working with shallow clones](#working-with-shallow-clones)
- [git merge](#git-merge)
- [git branch](#git-branch)
  - [git branch shallow clone](#git-branch-shallow-clone)
- [git pull](#git-pull)
- [git push](#git-push)
- [git stash](#git-stash)
- [git tag](#git-tag)
- [git remote](#git-remote)
- [.gitignore](#gitignore)

### Contents / Tooling

- [Comparing two different git branches](#git-tooling-comparing-two-different-git-branches)
- [Working with `git-crypt`](#git-tooling-working-with-git-crypt)
  - [`git-crypt` workflow](#git-tooling-git-crypt-workflow)
- [git GPG](#git-tooling-gpg)
- [Working with **git hooks**](#git-tooling-working-with-hooks)
- [Working with Identities](#git-tooling-working-with-identites)
- [git Troubleshooting](#git-tooling-troubleshooting)
  - [Troubleshooting GnuPG](#git-tooling-troubleshooting-gnupg)
- [Unsorted](#unsorted)
- [Useful Links](#git-useful-links)
- [TODOs](#git-todos)

<a id="git-gotchas"></a>

## Gotchas 😬 [🔝](#contents)

### Working with multiple forks in a single git repo

#### Use Case _Working with the Marlin Firmware_

Git allows me to track multiple remote _forks_ in a single git repo which is helpful for containing different branches of different forks of a single project within a single local dir / git repo.  However there are some caveats when setting up a project this way.  These notes should not be taken as gospel but rather considered a _reasonable_ practice, and **not** even considered a **best** practice, for the fact that I haven't extensively use git for such means.

For my particular use case, I forked the Marlin Firmware for a GitHub to work on my local changes of the Marlin source for my specific 3d printer. I setup my fork to be the **origin** of the marlin fork, and set the **upstream** to be the official Marlin repo, so that I can pull in upstream changes from the official marlin repo at my leasure, while maintaining my local changes and not creating an entire mess of the project.  That said, [InsanityAutomation](github.com/InsanityAutomation/Marlin) maintains an active fork of the Marlin repo specific to Creality printers, which I would also like to checkout branches and experiment with features from his / her fork. I might have forked and cloned InsanityAutomation's fork of Marlin as well within a completely separate local directory on my box, and that seems like a _code smell_ for maintaining separate local directories of essentially the same proect, so instead forking forks and forgetting what is exactly where, since _IA_ forked the same git project as myself, and I setup my local fork of Marlin to track his fork of Marlin, so I only have one directory on my box containing the Marlin source, but have setup multiple _remotes_ tracking multiple forks of the Marlin firmware.

##### Example

To list all remotes _can be considered remote git projects_ that are forked from the Marlin source.

```shell
git remotes
```

###### Output

```shell
InsanityAutomation      https://github.com/InsanityAutomation/Marlin (fetch)
InsanityAutomation      https://github.com/InsanityAutomation/Marlin (push)
origin  https://github.com/ipatch/Marlin.git (fetch)
origin  https://github.com/ipatch/Marlin.git (push)
upstream        https://github.com/MarlinFirmware/Marlin (fetch)
upstream        https://github.com/MarlinFirmware/Marlin (push)
```

The remotes can be modified with the git subcommands

```shell
git remote add [NAME OF REMOTE] [https://github.com/[USER]/[PROJECT].git]
echo "example"
git remote add origin https://github.com/ipatch/Marlin.git
```

If a _remote_ needs to be updated

```shell
git remote set-url [NAME OF REMOTE] [UPDATED URL]
```

❗️ Even though the local git fork is setup to track a remote, such as for my case, my local fork of Marlin is tracking the official git repo / project, I'm also tracking the _InsanityAutomation_ fork of Marlin, thus the multiple _remotes_, and with out fetching the _objects_ (using that term very loosely here), I will **not** be able to checkout any of the branches specific to the _IA_ fork of marlin, to checkout a remote fork's branch, first **fetch** the remotes _objects_

```shell
git fetch [NAME OF REMOTE]
echo "my use case"
git fetch InsanityAutomation
```

After fetching the _objects_ (I'm considering these to the _IA_ specific branches of the Marlin project). I can fetch a branch specific to the _IA_ fork of Marlin.

```shell
git branch --all
```

```shell
git checkout [NAME OF REMOTE/NAME OF BRANCH]
echo "my use case"
git checkout --track InsanityAutomation/CrealityDwin2.0_Bleeding
```

> I've had mixed results with using `git checkout --track` for pulling in a new upstream branch into a local fork of an upstream project, the below command may also work if issues arise with the above methods

```shell
git fetch upstream
git fetch upstream [BRANCH_NAME]
git remote set-branches --add [NAME_OF_REMOTE] [BRANCH_NAME]

echo "verify remote branch exists in local fork/repo"

git branch --all
```

❗️ I'd highly suggest creating a local branch from the freshly checked out branch so things **do not** become an entire mess in the future.

## Gotchas _resumed_

To download a single directory folder or directory from GitHub the easiest solution I've found is to use **svn checkout**

```shell
svn checkout https://github.com/ipatch/dotfiles/trunk/install
```

`git` can not expand SHELL environment variables stored in the `.gitconfig`, ie. `$HOME` will not be expanded in `.gitconfig`.

When creating folders / directories within a git repo remember there must be a file placed within the directory ie. a `.gitkeep` file in order for git to start tracking the directory.

To remove files from local & remote git repositories

```conf
git rm --cached /path/to/mr-fancy-pants
```

> Make sure to add /path/to/mr-fancy-pants to `.gitignore` after removing the cached files.

<a id="git-gotchas-working-with-remote-branches"></a>

### Gotchas _working with remote branches_ [🔝](#contents)

🚨 make sure there is a **tracking information** setup for the branch if trying to fetch remote counterparts without merging them, ie. `git remote update` will not print any warnings or errors when run on a local branch without a remote counterpart. _true story_

To setup a remote tracking branch for the local working branch for a git project

```shell
git branch --set-upstream-to=origin/[mr-fancy-branch] [mr-fancy-local-branch]
```

> local branches generally have the same name as their remote counterparts.

<a id="git-github-notes"></a>

## GitHub Notes [🔝](#contents)

To find the date of the first commit for a GitHub repo divide the total number of commits by thirty five _35_, ie. (the number of commits displayed per page when viewing the commit history for a project on GitHub).

<strong>Ex</strong>

```conf
2600 / 35 ~= 74.2...
```

Round **74.2** up to **75** and the first commit for a project will be displayed on the 75th page of the git repo.

```conf
https://github.com/mr-fancy-42/repo/master?page=75
```

To view the history / log of a GitHub wiki

```conf
https://github.com/[USER]/[REPO]/wiki/_history
```

```conf
https://github.com/mr-fancy-user/42/wiki/_history
```

To test and make sure OpenSSH is working properly with GitHub

```shell
ssh -T git@github.com
```

should output the below,

```conf
Hi ipatch! You've successfully authenticated, but GitHub does not provide shell access.
```

To search for a particular file on GitHub.com

```conf
“tmux.conf” in:path
```

<a id="git-working-with-other-repos"></a>

### Working with other repos [🔝](#contents)

If local fork of a project, ie. my fork of `asdf` is several commits behind the upstream counterpart, upstream commits can be merged into the master branch of the local fork.

1. Fetch the upstream changes

```shell
git fetch upstream master
```

> The above git command will not merge remote changes into local fork.

To merge remote changes into local fork's master branch

```shell
git pull upstream master
```

2. Switch to local fork's master branch

```shell
git checkout master
```

3. Merge upstream changes into local fork's master branch

```shell
git merge upstream/master
```

To push remote changes merged into local fork from running prior `git` commands

```shell
git push origin master
```

<a id="git-github-useful-links"></a>

### GitHub _Useful Links_ [🔝](#contents)

- [performing searches on GitHub.com](https://help.github.com/articles/searching-code/)
- [hub](https://hub.github.com/)
- [GitHub - Creating project pages](https://help.github.com/articles/creating-project-pages-using-the-command-line/)
- [GitHub **Syncing a fork**](https://help.github.com/articles/syncing-a-fork/)
- [StackOverflow **push remote changes to local fork**](https://stackoverflow.com/questions/17200158)
- [Viewing a GitHub's wiki history](https://help.github.com/articles/viewing-a-wiki-s-history-of-changes/)

<a id="git-rebase"></a>

## git rebse [🔝](#contents)

`git rebase` is useful for working on a forked project from GitHub, and one wants to condence all their local / remote commits to one **substantial** commit for easy PR's to the maintainers of the main repo of the locally forked project.

### git rebase Example

<div align="center">

<img src="https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/git-squash-commits.gif" alt="" width="800">

</div>

### git rebase Use case [🔝](#contents)

You have forked a project on GitHub, and your project is ~ 35 commits ahead of it's forked counterpart.  You want to **squash** all local 35 commits into one.

To start an interactive rebase session.

```shell
git rebase -i
```

The above command will open up the `$EDITOR` and each commit can be marked with a one letter value described in the editor session, ie. `s` for squash commit.

If the ~ 35 commits have been pushed to GitHub one can push the rebase to a remote repo **if no one else is working with the remote repo**.

To **force** push a rebase to GitHub

```shell
git push origin +master
```

If the **interactive** rebase encouters issues, one will have to handle merge conflicts, usually by running `git add --all` and then running `git rebase --continue` to continue with the rebase.

To change the commit message after rebasing

```shell
git commit --amend -m "my fancy ammended commit"
```

To overwrite all local changes with those of the **upstream master** branch

```shell
git pull --rebase upstream master
```

<a id="git-rebase-troubleshooting"></a>

### git rebase Troubleshooting [🔝](#contents)

To **abort** a rebase

```shell
git rebase --abort
```

<a id="git-reset"></a>

## git reset

To switch / checkout or rollback / revert a paritcular branch / tag / commit

```shell
git reset --hard [tag|branch|commit ID]
```

<a id="git-submodules"></a>

## git Submodules [🔝](#contents)

To pull the latest changes from a remote repository for a submodule

```shell
git submodule update --recursive --remote
git pull --recurse-submodules # or
git pull upstream master --recurse-submodules # or
git submodule foreach git pull origin master # or
```

> When cloning a git repo that contains submodules, the submodule git repos will always clone with `detached HEAD`.  see [this](https://stackoverflow.com/a/20797186/708807)

To add a `.wiki` GitHub repo as submodule to the parent repo

```shell
git submodule add https://github.com/ipatch/theairportwiki.wiki.git .wiki
```

To remove a link related to a submodule

```shell
git ls-files --stage | grep 160000
```

Output will look something similar to,

```conf
160000 e2b695b0432a600ff6d023ed4c9b9f3516673c7f 0	config/base16-shell
160000 911459645f76c7fb977520beddec2d552117e7b2 0	config/config/base16-shell
```

```shell
git rm --cached config/config/base16-shell
```

To push all git repos including submodules with staged commits

```shell
git push --recurse-submodules=on-demand
```

<a id="git-troubleshooting-submodules"></a>

### Troubleshooting git submodules [🔝](#contents)

If you run into the below error when working git submodules

```conf
mr-fancy-42-repo already exists in the index
```

1. Remove the submodule folder / directory
2. Remove the **git cache** for the folder / directory
3. Then reinitialize submodule

```shell
rm -rf /path/to/mr-fancy-42-repo
git rm -r /path/to/mr-fancy-42-repo
git submodule add [mr-fancy-42-submodule-repo] /path/to/initialize/submodule/repo
```

<a id="git-clone"></a>

## git clone [🔝](#contents)

> ⚠️  When performing a **git clone** git defaults to cloning all **meta data** related to the **master** branch.

To clone a repository with a specified history use the `--depth` flag, ie. 50 specifies the last number of commits to be cloned into the local git repo.

```shell
git clone --depth 50 git@github.com:ipatch/dotfiles.git
```

To clone a specific branch from a particular repo

```shell
git clone -b [branch-name] [remote-repo.git]
```

To clone repo submodules after a repo has already been cloned.

```shell
git submodule update --init --recursive
```

To clone a repo and all included submodules in the repo

```shell
git clone --recurse-submodules https://tld.com/username/repo.git
```

<a id="working-with-shallow-clones">

### Working with shallow clones

A git repository can be cloned with a depth of **1** which can be considered a shallow clone of a repo, which will not expose the remote repo branches to the locally cloned repo.  That said, there is a bit of a work around to _fetch_ and _checkout_ out a remote branch that does exist locally.

<strong>Example</strong>

```shell
git clone --depth=1 https://github.com/ipatch/KegCop
git config remote.origin.fetch +refs/heads/\*:refs/remotes/origin/\*
git fetch --unshallow
git co dev
```

An alternative to the above method of checking out remote branches on a locally shallowed cloned repo

```shell
git clone --depth=1 https://github.com/ipatch/KegCop --no-single branch
```

<a id="git-checkout"></a>

## Working with `git checkout`

**git checkout** can be used to selectively upgrade a file or a hunk of files from one branch to another.

<strong>Example</strong>

Some updates were applied to a directory of files on the **master** branch and one wants to update a branch with only files from a specific directory that were changed on the master branch.

```shell
git checkout branch-that-needs-updating
git checkout master -- [./path/to/hunk/dir/of/files]
```

> Files can be selectively updated interactively if preferred.

```shell
git checkout branch-that-needs-updating
git checkout -p master -- [./path/to/hunk/dir/of/files]
```

To undo the applied changes

```shell
git reset [./path/to/hunk/dir/files]
```

<a id="git-clean"></a>

## git clean [🔝](#contents)

To **clean** artifacts when **configuring** and **building** projects from within the git project root

```shell
git clean
```

> The above command is useful for cleaning artifacts from running the below commands

- `./configure`
- `make`

<a id="git-rm"></a>

## git rm [🔝](#contents)

To remove a file from a git repository, and stop tracking the file with git

```shell
git rm mr-fancy-file.txt
```

<a id="git-rm-use-case"></a>

### git rm _use case_

You have accidently pushed local files to a remote repository, and now you do not want the files on the remote repository

```shell
git rm --cached -r .
```

> The above command will remove all cached files in the working directory.  ⚠️  Remember to update the `.gitignore` for the repo to reflect the new changes.

<a id="git-merge"></a>

## git merge [🔝](#contents)

###### #git #single #merge #OneFile #checkout #hot #HotFix

To merge in a single file from a remote counterpart from a different branch or even a different remote, ie. _upstream_

```shell
git fetch
git checkout upstream/master [path/to/file]
```

To continue a _merge_ after fixes have been applied because an _automerge_ / _auto merge_ failed for whatever reason.

```shell
git merge --continue
```

To merge in a single file from a development branch into master.

```shell
git checkout master
git checkout --patch dev-branch ./path/to/file
```

> If ./path/to/file does not exist omit the `--patch` flag

To merge two git repos with unrelated histories

```shell
git merge --allow-unrelated-histories
```

To resolve changes that can not be auto merged, use **the_platinum_searcher** along with **fish** and **sed** to search for certain patterns within the `Formula` directory

ie. to remove all lines where the first char begins with `=` and ends with `=`

```shell
for i in *.rb
  sed -i -e 's/^==$//g' $i
end
```

ie. to remove all lines that start with `>>>>>>> [followed-by-a-41-char-hash]`

```shell
for i in *.rb
  sed -i -e 's/>>>>>>>.*//g' $i
end
```

ie. to remove all occurences of `<<<<<<< HEAD`

```shell
for i in *.rb
  sed -i -e 's/<<<<<<< HEAD//g' $i
end
```

<a id="git-branch"></a>

## git branch [🔝](#contents)

To create a new branch and switch to it after creating it with one command _to rule them all_

```shell
git checkout -b "mr-fancy-pants-branch"
```

To get a list of _remote_ branches for the current _git_ repo / project

```shell
git branch -r
```

> As of June 26 2018, I don't think git provides a facility to checkout all remote branches from a remote repo. 🤷  That said, the below two commands pair well 🍷 🧀  with each other.

```shell
git branch --all
```

```shell
git checkout "mr-fancy-42-remote-branch"
```

To list all branches of a git repository

```shell
git branch -a
```

To checkout a remote branch that presently isn't available locally

```shell
git co mr-fancy-42-branch/develop
```

To delete a local git branch

```shell
git branch -d mr-fancy-pants
```

To delete a remote branch

```shell
git push origin --delete mr-fancy-pants
```

To push a locally created branch to its remote counterpart

```shell
git push -u origin [mr-fancy-branch]
```

To rename a branch locally and remotely

```shell
git branch -m [old-branch-name] [new-branch-name]
```

<a id="git-branch-advanced-usag"></a>

### git branch Advanced Usage 🙄 [🔝](#contents)

To remove a reference from a local repo to a remote branch that no longer exists

```shell
git fetch --prune
```

> The above command will update local refs to remote counterparts

To delete all local tracking branches that don't exist on the remote

```shell
git branch -r | awk '{print $1}' | egrep -v -f /dev/fd/0 <(git branch -vv | grep origin) | awk '{print $1}' | xargs git branch -d
```

> The above command will need to be run bash

<a id="git-branch-rename-workflow"></a>

### git branch rename workflow [🔝](#contents)

1. rename the branch locally
2. push new branch name to remote repository
2. delete old-branch locally
3. delete old-branch remotely

<a id="git-branch-shallow-clone"></a>

### git branch shallow clone [🔝](#contents)

When working with a shallow clone of a git repo, remote branches can not be checked out using standard methods.  The procedure for checking out a remote branch from a shallow clone is as follows.

```shell
git clone --depth 1 git@github.com:user/repo.git
git remote set-branches origin 'remote_branch_name'
git fetch --depth 1 origin remote_branch_name
git checkout remote_branch_name
```

<a id="git-pull"></a>

## git pull [🔝](#contents)

To undo a `git pull`

```shell
git reset --hard
```

To reset a repo from its upstream counterpart

```shell
git remote update
git reset --hard upstream/master --
```

<a id="git-push"></a>

## git push [🔝](#contents)

To push a submodule repo, ie. the repo that houses this wiki 🙋 to a specific remote repo, ie. [notabug.org](https://notabug.org)

```shell
git push notabug.org master
```

> The remote repo name is contingent on the name of the remote repo in the **config** file for the git project.

To push local changes to a remote repo and overwrite the remote changes

```shell
git push -f [remote-repo-name] [branch]
```

<strong>Ex</strong>

```shell
git push -f notabug.org master
```

> **-f** flag force local changes to overwrite remote counterparts.

<a id="git-stash"></a>

## git stash [🔝](#contents)

To create a stash with a specific **name**

```shell
git stash save [mr-fancy-42-stash-name]
```

To **git stash** only a specific file

> Requires git ≥ 2.13

```shell
git sash push -m [NAME-OF-STASH] /path/to/stashed/file
```

To blow up 💣 local changes and overwrite with the remote counterparts

```shell
git stash --include-untracked
git pull
```

🚨 To remove all local entries from the local stash

```shell
git stash clear
```

To list all local entries in the local stash

```shell
git stash list
```

To apply a stash to the current branch

```shell
git stash apply
```

To **git stash drop** a specific / single stash on the **git stash** stack / list

> fish shell requires escaping curly braces

```shell
git stash drop stash@\{42\}
```

If the applied stash looks good, then it can be removed with the **drop** command.

```shell
git stash drop
```

<a id="git-tag"></a>

## git tag [🔝](#contents)

To create a git tag for a particular commit

```shell
git tag v0.1.0
```

To print or show all the tags for a git repo

```shell
git tags
```

To push git tags to a remote repo

```shell
git push origin master --tags
```

To checkout and work with a specific tag release of a git repository

```shell
git checkout tags/[mr-fancy-tag-name] -b [mr-fancy-branch]
```

To check out all tags for a particular repo

```shell
git fetch --all --tags
```

To delete a tag

```shell
git tag -d [mr-fancy-tag-name]
```

<strong>Example</strong>

```shell
git checkout tags/v0.0.8
```

> The above command will checkout the release v0.0.8 in a detached head state.

To verify GPG signed tag release

```shell
git tag --verify [v[MAJOR.MINOR.PATCH]]
```

<a id="git-tag-troubleshooting"></a>

### git tag _troubleshooting_ [🔝](#contents)

To delete a remote tag stored a git repository somewhere

```shell
git push --delete origin [mr-fancy-tag]
```

To delete a local tag

```shell
git tag --delete [mr-fancy-tag]
```

To make a tag point or reference a particular commit

```shell
git tag -a [mr-fancy-tag] [commit-hash-bdeb92d] -m "mr-fancy-tag-message-here"
```

To push the newly created tag to a remote repository

```shell
git push --tags origin master
```

<a id="git-remote"></a>

## git remote

To set the **origin** URL / remote for a git repo

<strong>Ex</strong>

```shell
git remote set-url origin git@github.com:<user_name>/<repo_name>.git
```

Example

```shell
git remote set-url origin git@github.com:ipatch/neomutt.git
```

To add an additional **origin** to existing git repo

```shell
git remote set-url --add origin git@gitlab.com:truckmonth/dotfiles.git
```

To add an additional remote with a **different** name

```shell
git remote add gitlab git@gitlab.com:truckmonth/dotfiles.git
```

To add an upstream repo that Pull Requests can be set to from a local fork

```shell
git remote add upstream git@github.com:GitOrg/mr_fancy_42_project.git
```

> The above command is useful for setting up a clone to send local changes to an upstream repo.

To verify the new upstream repo has been added

```shell
git remotes
```

To manually modify the remotes for a git repo

1. Edit `.git/config`
2. Look for the **[remote "origin"]** heading and edit accordingly.

<a id="configuring-a-remote-fork"></a>

### configuring a remote fork [🔝](#contents)

- [**GitHub** Configuring a remote fork](https://help.github.com/articles/configuring-a-remote-for-a-fork/)

<a id="gitignore"></a>

## .gitignore [🔝](#contents)

To see the value, ie. the file for handling `USER` specific ignores

```shell
git config --list --show-origin
```

To set a **global** ignore file for a particular user

```shell
git config --global core.excludesfile "$XDG_CONFIG_HOME/git/ignore"
```

> To get the above command to work properly on both a macOS environment and a Linux box, link the `/home` dir on macOS to the `/Users` dir, and put `/home/[username]/.config/git/ignore` in the `gitconfig` file, and everything should be kosher ✡️

<a id="tshooting-gitignore"></a>

### Troubleshooting .gitignore [🔝](#contents)

As of git >= 1.8.2 git supports `**` in a **.gitignore** file.

<strong>Ex</strong>

```conf
**/node_modules/*
```

> The above line should ignore all files within a **node_modules** directory.

If the files are already being tracked 🚐 by git, then they will have be removed from the **git cache**

<strong>Ex</strong>

```shell
git rm -r --cached node_modules
```

<a id="git-macos"></a>

### macOS [🔝](#contents)

To avoid pushing the infamous 🙈 `.DS_Store` files on macOS add the below line to your `.gitignore`, [💳](https://stackoverflow.com/a/26454988/708807)

```conf
**/.DS_Store
```

> The above line in a `.gitignore` file will recursively ignore all `.DS_Store` files from a git repo or in a git project.

<a id="git-diff-patch"></a>

## Working with `diff` and `patch` [🔝](#contents)

To apply a _git diff_ file to the current branch of a git repo [learn more](https://stackoverflow.com/questions/12320863)

```shell
git apply mr-fancy.diff
```

[A great 👌 write up for working with `diff` and `patch`](https://code.tutsplus.com/articles/10-terminal-commands-that-will-boost-your-productivity--net-14105)
The diff command can be used to update an old file against a new file.

```shell
diff originalFile newFile > changes.patch
```

To update the original file

```shell
patch originalFile changes.patch
```

<a id="git-tooling-comparing-two-different-git-branches"></a>

## Comparing two different git branches

A standard install of **git** from a package manager on a *nix based system will more than likely provide the below visual tools for working with **git**.

- gitk
- git gui

An alternative to using a GUI based tool is to inspect the diff from two different branches using the below workflow

```shell
git checkout master
echo "or check brachA"
git merge --no-commit --no-ff branchB
```

After merging **branchB** into **branchA** it should become easy to do a `git diff` and `git status` to inspect the changes, if there are any.

Also if the project is hosted on GitHub then GitHub provides a web based diff tool to compare two different branches of a repo

```conf
https://github.com/[USER]/[REPO]/compare
```

<a id="working-with-git-crypt"></a>

## Working with `git-crypt` [🔝](#contents)

⚠️ When working with **git-crypt** and the repo is in a **unlocked** state, my prompt, [theme-neolambda](https://github.com/ipatch/theme-neolambda) will display a dirty working tree, ie. a **+1** in the git prompt, even though there are no files that need to be added or commited.

To unlock a repo using **git-crypt**

```shell
git-crypt unlock
```

To lock a repo with **git-crypt**

```shell
git-crypt lock
```

<a id="git-crypt-workflow"></a>

### `git-crypt` workflow [🔝](#contents)

1. Update `.gitattributes` to include the file that you want encrypted

**Ex**

```conf
mr-fancy-42-secret filter=git-crypt diff=git-crypt
```

2. Run, `git-crypt init` to update the keys for the repo, because the `.gitattributes` file was updated.
3. Copy `mr-fancy-42-secret` file to repo, and then use standard git workflow.

<a id="git-crypt-workflow-take-2"></a>

## git-crypt Workflow take 2 🎬 [🔝](#contents)

___the git-crypt two step___ goes as follows,

1. Obviously the working repo needs to be initialized using **git-crypt** with the below command.

```shell
cd /path/to/secret/sauce/git/repo
git-crypt init
```

2. Create a `.gitattributes` file within the repo root.

```shell
touch .gitattributes
```

> Now this is where things become highly opinionated.

3. Open the `.gitattributes` file  with preferred text editor.

```shell
nvim .gitattributes
```

4. Add the below lines to the `.gitattribues` file

```conf
*.shu filter=git-crypt diff=git-crypt
```

> From my experience the above line should recursively encrypt all files throughout the repo that have an extension with `.shu`.

5. Save and close the `.gitattribues` file.

6. Add, move, copy files with `.shu` extension to repo 

7. Verify files are encrypted

```shell
git-crypt status | grep -i "shu"
```

<img width="508" alt="screen shot 2018-07-28 at 2 32 17 pm" src="https://user-images.githubusercontent.com/613805/43359982-182b3d6c-9273-11e8-80a1-c828f100bec7.png">

7b. Files can be **force** encrypted with the below command

```shell
git-crypt status -f
```

> The above command will print error messages if there is any issue with staging or committing the encrypted files.

8. Stage, commit, push files as required

```shell
git add --all
git commit -m "??"
git push
```

> See **gotcha** section if and when running into issues.

<a id="git-crypt-gotchas" />

## Gotchas [🔝](#contents)

<a id="git-crypt-stage-whitelisted-files"></a>

### Staging a white listed file in a locked repo state

If a file is created, while **git-crypt** has a repo in a locked state, and even if the file is white listed in the `.gitattribues` to be encrypted, the file will not be encrypted when staging an "untracked" file in a git repo.  From my personal experience I run into the below issue.

<img width="712" alt="screen shot 2018-07-28 at 1 42 31 pm" src="https://user-images.githubusercontent.com/613805/43359730-e8f602b2-926c-11e8-83d1-21f984c6aa66.png">

To get around such mentioned issue, make certain the repo **isn't** in a "locked state" when adding a new file that conforms to the `.gitattributes` file for files being encrypted with `git-crypt`. So before adding a new `.shu` file to the repo make certain the repo is in an unlocked state.

```shell
git-crypt unlock
```

Then stage the file to be committed.

```shell
git add --all
git commit -m "add some secret sauce ?? to the repo
```

> Optional, verify the newly added and committed file has been encrypted
> ```git-crypt status | grep -i "shu"```

<img width="523" alt="screen shot 2018-07-28 at 1 55 58 pm" src="https://user-images.githubusercontent.com/613805/43359776-32ac892a-926e-11e8-9c8d-7756a4814c88.png">

> The repo still should probably be in a locked state before pushing files to a public repo, so one should lock the repo.  The present [fish prompt](https://github.com/ipatch/theme-neolambda) I'm using will display dirty working tree even if all files have been added and committed, that said to alleviate the dirty working tree prompt, lock the repo using git-crypt. 

```shell
git-crypt lock
```

Now one can push the encrypted files to a public git repository.

```shell
git push
```

> Optional one can verify the files have been encrypted by trying to view the file on the public repo.

<img width="992" alt="screen shot 2018-07-28 at 2 04 24 pm" src="https://user-images.githubusercontent.com/613805/43359825-2f74d306-926f-11e8-96e9-d25ea9b07696.png">

<a id="git-crypt-update-encrypted-files"></a>

### Updating white listed encrypted files

The repo will need to be placed back in an unencrypted state in order to modify / update file that has been encrypted using **git-crypt** because the file locally will be in an encrypted state, which can be verified by opening a encrypted file in a text editor.

<img width="712" alt="screen shot 2018-07-28 at 2 09 36 pm" src="https://user-images.githubusercontent.com/613805/43359846-e6a8b1dc-926f-11e8-8cb9-a881e615a119.png">

To put the repo back in a state where files can be updated

```shell
git-crypt unlock
```

Then, update white listed encrypted files accordingly.  To the best of my knowledge, the repo can remain in an **unlocked** state if the `.gitattribues` file has not be modified, and the updates to the white listed encrypted files can be **added**, **committed**, and pushed to a public repo, and should remain encrypted on the repo, while the repo is in **unlocked** state locally. Thus, my reasoning for adding a `.shu` extension to files that should be white listed for encryption, ie. only one rule needs to be added to the `.gitattribues` file.

## Homework [🔝](#contents)

- [ ] write a git hook to unencrypt `.shu` files, copy the `secrect.sause.shu` file to `secret.sause`, ie. without the `.shu` extension within the same directory and add and verify the `secret.sauce` file is in the global `.gitignore` file for the repo.

<a id="git-gpg" />

## git GnuPG [🔝](#contents)

To restart / kickstart a **gpg-agent**

```shell
gpg-connect-agent reloadagent /bye
```

## git troubleshooting / gpg, gnupg

on my arch linux box i had to type in my personal access (github PAT) every time i ran `git push` in order persist my credentials through reboots i settle on installing `yay -S git-credential-manager-core-bin` followed by `yay -S pass`. with those two utilities and properly configured `.gitconfig` git with **gpg** should be able to persist crendentials through reboots, similiar to how macos stores credentials within its keychain(s). 

see my **todos** in the main repo readme for links & refs to setup **git-credential-manager** with **pass**

 > error message / gpg #search term #searchterm

```
There is no assurance this key belongs to the named user
```

to resolve the above error message [learn more][lm5]

```
gpg --edit-key <KEY_ID>
gpg> trust

1 = I don't know or won't say
2 = I do NOT trust
3 = I trust marginally
4 = I trust fully
5 = I trust ultimately
m = back to the main menu

Your decision? 5
Do you really want to set this key to ultimate trust? (y/N) y

gpg> quit
```

[lm5]: <https://stackoverflow.com/a/34132924/708807>

### Working with git and GnuPG [🔝](#contents)

<a id="working-with-gnupg"></a>

#### git / gnugpg / Useful Links

##### ../../../ setting up a new computer to work with existing GNUGPG keys

- [setup new box with existing GPG keys][ul2], _in short_, export existing public/private keypair scp keys to new box, import new keys

troubleshooting, _search query_, linux git credential-osxkeychain is not a git command

[fcc git setting credential helper][ul1]

[ul1]: <https://www.freecodecamp.org/news/how-to-fix-git-always-asking-for-user-credentials/>
[ul2]: <https://www.debuntu.org/how-to-importexport-gpg-key-pair/>

---

To set the PGP program to GnuPG within a `.gitconfig`

```shell
git config --global gpg.program gpg
```

To setup a `.gitconfig` to sign commits for a repo

```shell
git config commit.gpgsign true
```

> The above config line will sign all commits and not require `-S` flag when making a commit.

To setup git to sign all commits from the localhost

```shell
git config --global commit.gpgsign true
```

To setup GnuPG to always sign commits, and to not require a passphrase 🤞, **gpg-agent** to th rescue ⛑

> **gpg-agent** and **gpg** as of July 3 2018 share the same version, ie. **v2.2.8**

```shell
brew install pinentry
gpgconf --kill gpg-agent
gpg -K --keyid-format SHORT
gpg2 --gen-key
gpg2 -K --keyid-format SHORT
```

> sec rsa2048/12345678

```shell
git config --global user.signingkey 12345678
```

To sign a commit using GnuPG

```shell
git commit -S -m "mr fancy commit message"
```

<a id="gnupg-working-with-github"></a>

### Setting up GitHub to work with GnuPG [🔝](#contents)

<a id="gnupg-add-public-key-to-github"></a>

#### Adding a GnuPG public key to GitHub [🔝](#contents)

1. List the GnuPG keys for both public and private key pairs.

```shell
gpg --list-secret-keys --key-id-format LONG
```

2. Copy the GPG key ID

```conf
sec   rsa2048/012345678ABCDEF0 2018-07-02 [SC]
```

<strong>Ex</strong>

```shell
echo "012345678ABCDEF0" | pbcopy
```

3. Put the GPG **public key** into the system clipboard.

```shell
gpg --armor --export 012345678ABCDEF0 | pbcopy
```

4. Then paste the contents of the clipboard into GitHub settings for working with keys.

```conf
https://github.com/settings/keys
```

> The above link will only work if logged into GitHub.

Edit `config.fish`

```shell
 set -gx GPG_TTY (tty)
```

> iTerm2 may need to be restarted for gpg to pick up on new passphrase settings, and the passphrase may need to be entered at least once for the gpg-agent to capture the passphrase permanently.

<a id="git-workflow-working-with-hooks"></a>

## Working with git hooks [🔝](#contents)

> 🚨 When  modifying or editing hooks at a `$USER` scale, I consider it a best practice to run, `git init` in the project repo in order for updates made withint the `hooks` dir to ripple down to the project repo.

<a id="working-with-identities"></a>

## Working with Identities [🔝](#contents)

For a good explanatioin about working with different git `user` accounts in a `.gitconfig` see [this](https://stackoverflow.com/a/43009080/708807)

<strong>TL;DC</strong>

Within a git repo run

```shell
git identity github
```

to set the identity for a particular git project.

> Global `user.name` and `user.email` will need to be unset with this approach

<a id="working-with-large-git-repositories"></a>

## Working with Large git Repositories [🔝](#contents)

<a href="useful-links-working-with-large-git-repositories"></a>

<strong>Ex</strong>

To remove unecessary objects from a git repository, ie. the **DerivedData** and **Pods** directory from a Objective-C project / repo.

1. Install [**bfg**](https://github.com/rtyley/bfg-repo-cleaner)

```shell
brew install bfg
```

> **bfg** requires some form of Java to be installed because it is written Scala

2. Clone and mirror the repo in question

```shell
git clone --mirror --recursive git@github.com:[USER]/repo.git
```

3. Remove the **Pods** and **DerviedData** objects from the repo

```shell
bfg --delete-folders 'DerivedData,Pods' repo
```

4. Reflog the repo and do a git garbage collection

```shell
cd repo.git
git reflog expire --expire=now --all && git gc --prune=now --agressive
```

5. Remove references to pull requests for the repo, specific to GitHub

```shell
git for-each-ref --format 'delete %(refname)' refs/pull | git update-ref --stdin
```

> The above **git** command removes references to pull requests which will prevent the newly refloged repo from being pushed to GitHub.

[**Credit**](https://stackoverflow.com/a/47778529) 

6. Push the newly refactored repo to GitHub

```shell
git push origin master
```

<strong>Optional</strong>

> If the repo has already been cloned, and one wants to update it with the newly pushed objects from GitHub

7. Fetch the remote changes from GitHub

```shell
git fetch origin master
```

8. Merge the changes into the **HEAD** of the already cloned repo in question.

```shell
git reset --hard origin
```

<a id="working-with-large-git-repos-useful-links"></a>

### Useful Links Working with Large git Repositories [🔝](#contents)

- [**bitbucket**](https://confluence.atlassian.com/bitbucket/reduce-repository-size-321848262.html)

<a id="git-tshooting"></a>

## git Troubleshooting [🔝](#contents)

### git Troubleshooting > Undo / Undoing Changes

**Scenario** I often start working in a project that is using _git_ and forget that I am on the master branch 👴🏻 and begin to modify files ie. update packages in a _package.json_ using **npm** or what not, and even though I have not stagged or committed the files, without the project being in source control it would be rather difficult to undo the changes I made using **npm**.  All that said, the easiest way I can think of to **undo** modified / changed files in a git repository that have not been stagged or committed is to run a

```shell
git checkout .
```

The above command will revert the above changes to a clean working state before the **npm** commands updated the _package.json_ file.

> **git stash** is an alternative way to save changes but also revert back to the clean working tree.

<a id="tshooting-gnupg"></a>

### Troubleshooting GnuPG with git [🔝](#contents)

If a repo is showing / registering commits as **unverified** but other repos are showing **verified** compare the repo configuration files, ie. `.git/config` of the problematic repo with the working repo.  In my particular use case, my dotfiles repo had `[user]` settings contained within the `.git/config` that were making the commits for that particular repo univerified.  🤷

To print the files that were changed for a specific commit

```shell
git show --pretty="" --name-only [123456f]
```

> The complete git hash is not required, and only the short 7 char git hash is required, however if one can supply 41 char hex sequence that is preferred. 👍

To troubleshoot the below error messages

```conf
gpg: WARNING: server 'gpg-agent' is older than us (2.1.18 < 2.2.8)
gpg: Note: Outdated servers may lack important security fixes.
gpg: Note: Use the command "gpgconf --kill all" to restart them.
```

To restart an outdated gpg service

```shell
gpgconf --kill all
```

<a id="tshooting-git-commands"></a>

### Troubleshooting forking, ie. pushing / pull local with remote and upstreams [🔝](#contents)

To fix the dreaded **This branch is 12800 commits ahead of MrFancyRepo:master**

![branch-ahead](https://i.imgur.com/mKNoqKs.png)

1. Pull upstream changes

```shell
git reset --hard upstream/master
```

To sync a local origin with it's upstream counterpart

```shell
git remote update
git reset --hard upstream/master --
git push -f origin master
```

2. Push local upstream changes to remote origin

```shell
git push -f origin master
```

To fix `error: insufficient permission for adding an object to repository database .git/objects`

1. `cd /path/to/repo.git`
2. `chgrp -R groupname .`
3. `chmod -R g+rwX .`
4. `find . -type d -exec chmod g+s '{}' +`

To fix `(shallow update not allowed)`

```shell
git fetch --unshallow
```

git fatal The current branch master has multiple upstream branches, refusing to push

```shell
git config remote.origin.push HEAD
```

To restore from a detached head

```shell
git checkout master
```

> Make sure to create a local branch if changes have been made.

To remove a file from source control tracking

```shell
git rm --cached /path/to/file/to/be/removed.js
```

To test, and make sure you can properly authenticate with a git server such as github.com or bitbucket.org

```shell
ssh -T git@bitbucket.org
ssh -T git@github.com
```

To undo the currently staged commits

```shell
git reset
```

<a id="unsorted"></a>

## Unsorted

<a name="unsorted"></a>

### Unsorted / backporting a feature PR or bugfix to a prior release

the below block of text probably deserves a blog post of some sort, but don't really have an active blog going at the moment, so i guess this copy paste random braindump will have todo for the time being.

in short, i've been working with the freecad homebrew tap trying to get a working freecad formula file without much luck. there was an official 0.19.2 release earlier in 2021, however that build did not quite work on macos and from what i understand the macos CI was disabled when the CI was using travis due to macos cpu time limitations ie. the (builds were taking too long).

so when attempting to build freecad from the 0.19.2 tarball which brew install will do, because it is the most recent (insert air quotes) stable version of freecad. however the build can fail due to the capitalizations of certain files containing XERCESC instead of XercesC.

i still would prefer to build from the 0.19.2 tarball and use the pr #4960 from upstream freecad repo to fix the brew install issues. however applying the commit patch from the PR that github provides will fail due to the files having multiple changes, and for the fact there the PR fixes a file that isn't part of the 0.19.2 release.

now that, that is out of the way, a couple of useful commands and links below for attempting to backport a PR patch/diff to fix a bug

1. a pretty good blogpost or tech article about using patch and diff<br />
  https://www.howtogeek.com/415442/how-to-apply-a-patch-to-a-file-and-create-patches-in-linux/

one way to go about backporting the PR is to download the tarball make the necessary changes to the affected files. then extract the tarball again, and then create a patch file using the diff command. homebrew should be able to "slipstream" the patch into the install process.

so to create a patch from the two extracted tarballs of the freecad 0.19.2 release.

```
echo "below is the cmd i used to create a custom patch file of pr4960 for the 0.19.2 release"

diff -ruN FreeCAD-0.19.2/ FreeCAD-0.19.2.pr4960/ > backport.pr4960
```

some other useful  commands i came across were,

```
git am ...
git apply ...
```

👆 those two commands are useful for working with patch files in a git repository

to generate a `.patch` file from a working commit id in a git repository

```
$ git format-patch -1 commit-id
```

a good stackoverflow answer about resolving whitespace issues with git patches<br />
https://stackoverflow.com/a/34883081/708807

a decent stackoverflow answer about troubleshooting git merge conflicts after attempting to apply patch file<br />
https://stackoverflow.com/a/63148678/708807

a decent writeup on howto resolve git merge conflicts which can happen when attempting to apply a patch file to a working git repository<br />
https://phoenixnap.com/kb/how-to-resolve-merge-conflicts-in-git

### Unsorted / _Working with Git LFS_

- To setup a git repo to work with **git lfs** support [see](https://git-lfs.github.com/)
- To remove **git lfs** support from a repo [see](https://help.github.com/en/github/managing-large-files/removing-files-from-git-large-file-storage)

To completely wipe local origin changes with remote counter parts for a specific branch **[credit]**(https://stackoverflow.com/a/8135023/708807)

```shell
git remote
git reset --hard upstream/master --
```

> the above command should sync all commits from upstream master to origin master, so that both branches are even at the time of issuing the commands.

To find the _commit_ for a particular file for when it was first checked in to a git repo

```shell
git log --diff-filter=A -- /path/to/file
```

> the complete path to the file must be present, ie. just specifying only a filename will **NOT**  🌭 work. 

## Useful Links 🔗 [🔝](#contents)

<a name="git-useful-links"></a>

- [digitalocean, How To Rebase and Update a Pull Request][ul1]
- [do not issue pull requests to master branch](https://blog.jasonmeridth.com/posts/do-not-issue-pull-requests-from-your-master-branch/)
- [gist.github.com | how to test / experiment with github PR](https://gist.github.com/adam-p/15413fabef6cffecd897)
- [git-scm.com - working with submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [Changing a remote's URL in a git repo](https://help.github.com/articles/changing-a-remote-s-url/)
- [StackOverflow - Great 👌 answer for working with SVG on GitHub](https://stackoverflow.com/a/16462143/708807)
- [DigitalOcean - Setting Up a `git` server](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-private-git-server-on-a-vps)
- [StackOverflow - **git mergetool**](https://stackoverflow.com/a/163659/708807)

[ul1]: <https://www.digitalocean.com/community/tutorials/how-to-rebase-and-update-a-pull-request>


## TODOs [🔝](#contents)

<a name="git-todos"></a>

- [x] ~~add a Table on Contents to this document.~~
- [x] ~~figure out how to work with submodules, ie. `add`, `commit`, `push`~~
- [ ] add a `git lzy` ie. a **git lazy** command to inclusively **add** **commit** and **push** all changes in all repos, submodules included.
