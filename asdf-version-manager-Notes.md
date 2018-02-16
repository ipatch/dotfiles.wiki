When installing a specific version of ruby ie, 2.3.6 make sure to run the below command
```fish
asdf reshim ruby
```
After the above command is run, the shell environment should find specific gems related to that version of Ruby.
```fish
which rails
```
should output,
> /$HOME/$USER/.asdf/shims/rails

To fix nodejs with the current release `0.4.1` of `asdf` delete `node` and `npm` located in `$HOME/.asdf/shims` see [🙈](https://github.com/asdf-vm/asdf/issues/239#issuecomment-339296677)