### Useful Links

- [A demo of using radare with python to solve a password prompt](https://www.youtube.com/watch?v=zhQ1GhlgCMY)
- [Reverse engineering embedded software using Radare2](https://www.youtube.com/watch?v=R3sGlzXfEkU)
- [Radare2 A-Z](https://github.com/radareorg/r2con/blob/master/2016/trainings/02-a-to-z/r2con-AtoZ.pdf)
- [LinuxDays 2017 - Disassembling with radare2 - Tomáš Antecký](https://www.youtube.com/watch?v=zhQ1GhlgCMY)

> **rax2** is a program that will convert decimal numbers to hex

```shell
rax2 42
```
**Output**

```shell
0x2a
```

To convert a string of characters

```shell
rax2 -S HelloWorld
```

**Output**

```shell
48656c6c6f576f726c64
```
> H = 48, e = 65, etc etc, each char is appended to the number.

To convert binary using **rax2**

```shell
rax2 -b 01111010
```

**Output**

```shell
z
```

## rabin2

> A little program that prints diagnostic information about other compiled programs

Example,

```shell
rabin2 -g /bin/ls
```

## radare2

To launch a GUI web frontend for examining a binary

```shell
r2 -c=H </path/to/binary>
```
