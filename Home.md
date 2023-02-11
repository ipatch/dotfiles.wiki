# ipatch's ⚓️ dotfiles wiki

```
# run the below cmds when editing wiki on new box
git submodule init;
git submodule update --recursive --remote;
# more than likely submodules will requiring setting \
# branch to master from detached HEAD
```

## Contents

<a id="contents"></a>


- [Awesome Wikis](#awesome-wikis)
- [Useful Links](#useful-links)
  - [Randoms](#randoms)
  - [Machine Learning](#machine-learning)
  - [Computer Science](#computer-science)
  - [Shells](#shells)
  - [Social](#social)
  - [Humor](#humor)
  - [Working with dotfiles](#working-with-dotfiles)
  - [For your eyes only](#for-your-eyes-only)

##

To reference images contained within the `lib` directory of [this git repo](https://github.com/ipatch/dotfiles.wiki.git) _link for cloning repo_ **not** viewing, prepend the below URL at the beginning, before the media file name,

```
https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib
```

<a id="awesome-wikis"></a>

## Awesome Wikis 🙈 [🔝](#contents)

For information pertaining to Ruby, rails, Elixir, Phoenix framework & friends 👫

- [GitHub **crj.com wiki**](https://github.com/ipatch/crj.com/wiki)

For information pertaining to Apple AirPort devices, ie. routers and NAS's

- [GitHub **theairportwiki**](https://github.com/ipatch/theairportwiki/wiki)

For a pile of poop notes about homebrewing 🍺, ie. **analog** not package management.

- [GitHub **awesome-homebrewing**](https://github.com/ipatch/awesome-homebrewing)

> ⚠  Language specific notes, ie. documents that were perviously stored within this wiki submodule repo have been moved to **README.md** files in the respected [lang](https://github.com/ipatch/dotfiles/tree/master/lang) directory of my dotfiles repo. **Ex.** To see notes about working with the python 🐍 programming language, [click here](https://github.com/ipatch/dotfiles/tree/master/lang/python)

<a id="useful-links"></a>

## Useful Links [🔝](#contents)

- [zeef.com  _Find info through people_](http://zeef.com)

<a id="randoms"></a>

### Randoms

- [devhints.io](https://devhints.io/)

#### randoms / working with ventoy

when adding a persistent casper file to a debian based distro using ventoy with a live image, ventoy creates the below persistent file

```
/dev/mapper/vtoy_persistent
```

<a id="machine-learning"></a>

### Machine Learning

- [**github** tensorflow tutorials, links to YT videos](https://github.com/Hvass-Labs/TensorFlow-Tutorials)
- [**medium** Google and Uber’s Best Practices for Deep Learning](https://medium.com/intuitionmachine/google-and-ubers-best-practices-for-deep-learning-58488a8899b6)
- [**medium.com** Building a 3 layer nerual network](https://medium.freecodecamp.org/building-a-3-layer-neural-network-from-scratch-99239c4af5d3)

<a id="computer-science"></a>

### Computer Science

- [**medium.com** learn all data structures in a week](https://codeburst.io/i-learned-all-data-structures-in-a-week-this-is-what-it-did-to-my-brain-547194ed5047)
- [Desktop compare _2002_ to _2015_](https://anders.unix.se/2015/12/10/screenshots-from-developers--2002-vs.-2015/)

<a id="shells"></a>

### Shells

- [**Rosetta Stone of shells** hyperployglot.org](http://hyperpolyglot.org/unix-shells)

<a id="humor"></a>

### Humor

- [**reddit** PHP Humor](https://www.reddit.com/r/ProgrammerHumor/comments/7uugy8/id_rather_javascript/)
- [**Wikipedia** List of Emoticons](https://en.wikipedia.org/wiki/List_of_emoticons)
- [**Imgur** Program in **C** gifv](https://i.imgur.com/Yd00GWf.gifv)

<a id="working-with-dotfiles"></a>

### Working with dotfiles

- [**GitHub** fresh](https://github.com/freshshell/fresh)

<a id="for-your-eyes-only"></a>

### For your eyes only [🔝](#contents)

- [🙈](http://www.marvelarchive.com/cards/action_card.php?action=2_029&id=2)

<a id="todos"></a>

## TODOs

- [ ] work on setting up and experimenting with ZFS on macOS, and see if it can be used to optimize back ups of virtual machine disk images, **vdi**, **qcow**, **qcow2**, **vmdk** because as of right now the entire image is duped when making the simplest of changes to a virtual machine thus createing a ~ 50GB transfer for some virtual disk files using rsync.  **zfs** supposedly can use a _snapshot_ feature to optimize incremental backup of such things as virtual disk files.
