Homebrew 🍻 formula are stored in the following location on macOS (10.12.6)
```shell
/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Formula/
```
However, linuxbrew formula are more than likely located at the below path on Debian Jessie
```shell
/home/linuxbrew/.linuxbrew/Homebrew/Library/Taps/homebrew/homebrew-core/Formula/
```

To edit a formula, make sure the `$EDITOR` environment variable is set to your favorite text editor.
ie. in the fish shell,
```shell
set -x EDITOR /path/to/your/favorite/editor
```
Example
```shell
set -x EDITOR /home/linuxbrew/.linuxbrew/bin/nvim
```
Then one can edit the formula of choosing with the below command,
```shell
brew edit <name_of_formula.rb>
```
Example
```shell
brew edit weechat.rb
```
To list all installed packages with homebrew 🍻
```fish
brew list
brew cask list
```
To get the SHA 256 hash of a file
```fish
shasum -a 256 <name_of_file> | awk '{printf $1}' | pbcopy
```
---
### Useful Links 🔗
* [Official - search for formula](http://formulae.brew.sh/)
* [How to Create and Maintain a Tap](https://github.com/Homebrew/brew/blob/master/docs/How-to-Create-and-Maintain-a-Tap.md)<br />
* [Formula Cookbook for developers](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md)<br />
* [Python for Formula Authors](https://github.com/Homebrew/brew/blob/master/docs/Python-for-Formula-Authors.md)<br />
* [A deep dive 🏊 into homebrew dependencies](http://blog.jpalardy.com/posts/untangling-your-homebrew-dependencies/)