<a id="contents"></a>

# Table of Contents

- [General Notes](#general-notes)
- [Useful links](#useful-links)
- [TODOs](#todos)

<a id="general-notes"></a>

## General Notes

Emoji glyphs are stored as **png** images at different resolutions, ie. 20,32,40,48,64,96,160 pixels.

## Going on an emoji side quest

<strong>TL;DR</strong>

Install `uni2ascii` using your favorite package manager

To get the unicode for an emoji, ie. 💩

```shell
echo '💩' | uni2ascii -a U -q
```

Outputs

```shell
\u1F4A9
```

To get an emoji from unicode

```shell
echo '\u1F4A9' | ascii2uni -a U -q
```

Outputs

```shell
💩
```

<a id="useful-links"></a>

## Useful Links _in no particular order_

- [getemoji.com](https://getemoji.com/)
- [unix.stackexchange.com - print ASCII char by point codes](https://unix.stackexchange.com/questions/311904)
- [smashingmagazine.com - everything about emojis](https://www.smashingmagazine.com/2016/11/character-sets-encoding-emoji/)
- [wikipedia.org - code point](https://en.wikipedia.org/wiki/Code_point)
- [wikipedia.org - escape codes in C](https://en.wikipedia.org/wiki/Escape_sequences_in_C)
- [JS - convert emoji - Unicode code point escapes](https://mothereff.in/js-escapes)

<a id="todos"></a>

## TODOs
