<a href="contents"></a>

## Contents
- [Working with yarn on Debian](#working-with-yarn-on-debian)
- [Useful Links](#useful-links)

To set the **global** prefix bin where packages that are installed with yarn globally and store the binaires

```
yarn config set prefix ~/.config/yarn/global
```

> The above configuration command will create `bin` dir within `global` dir to store the symlinks to the globally installed binaries.

To print the path to where yarn will store the global binaries, ie. `create-react-app`

To upgrade a specific npm module / package using yarn

```
yarn upgrade package@version
```

Ex.

```
yarn upgrade marked@0.3.9
```

To upgrade a yarn package

```fish
yarn upgrade package@version
```

To print the global bin directory where yarn installs packages

```fish
yarn global dir
```

To print globally installed packages

```fish
yarn global list
```

To install a package globally for the $USER

```fish
yarn global add create-react-app --prefix /usr/local
```

> The above command will install `create-react-app` into `/usr/local`<br />

To add a package as a development dependency, see [🙈](https://yarnpkg.com/lang/en/docs/cli/add/)

```fish
yarn add <package> [-D/--dev]
```

<a href="working-with-yarn-on-debian"></a>

## Working with yarn on Debian

If the below error message arises run the command below the error message.

```fish
W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: https://dl.yarnpkg.com stable InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY
```

```fish
wget -qO - https://raw.githubusercontent.com/yarnpkg/releases/gh-pages/debian/pubkey.gpg | sudo apt-key add -
```

<a href="useful-links"></a>

## Useful Links
- [Upgrading a yarn package](https://yarnpkg.com/lang/en/docs/cli/upgrade/)
