## General tmux Notes

> tmux is short for terminal multiplexer

* By default all tmux key bindings will require a **_prefix_** key sequence before they are active.<br /> The **_prefix_** is initially defined as <kbd>control</kbd>+<kbd>b</kbd>

* tmux can be used for a 👩‍💻 paired programming 👨🏽‍💻 session, ie two people can login into the same tmux session and edit the same files.

## General tmux Usage
To start a new tmux session with a particular name
```fish
tmux new-session -s <session_name>
```
To list all the tmux commands
```fish
tmux list-commands
```
To list all the current key-bindings
```fish
tmux list-keys
```

To list available tmux sessions
```fish
tmux list-sessions
```
To detach from a tmux session<br />
<kbd>control</kbd>+<kbd>prefix</kbd> then <kbd>d</kbd>


To get scroll back history when using tmux with iTerm2, see [💳](https://stackoverflow.com/a/37879399/708807)

---

### Useful Links 🔗
[How to fix mouse breakage in tmux](https://gist.github.com/subfuzion/814b3360e9f0b2d89c08)

### TODO

- [ ] Read the following [article](https://medium.freecodecamp.org/tmux-in-practice-integration-with-system-clipboard-bcd72c62ff7b) about using shared clipboard to solve issues with cross system copy / paste.