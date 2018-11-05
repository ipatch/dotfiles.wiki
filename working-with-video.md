## Contents

- [Working with mpv](#working-with-mpv)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="working-with-mpv"></a>

## Working with mpv

To play a audio & video file, but **not** play the video portion of the file, ie. just decode and play the audio portion of the file.

```shell
mpv --vid=no /path/to/media/file.{mkv,mp4}
```

To control the volume output of the audio in mpv via CLI

<kbd>9</kbd> or <kbd>0</kbd>

<a id="mpv-hardware-decoding"></a>

### mpv Understanding hardware decoding in mpv

The main difference between hardware decoding vs. software decoding is that hardware decoding decompresses the binary blob of data, ie. the video file directly on the video card, where as with software decoding it is to my understanding that the binary blob of data will be decompressed via the CPU and then moved onto the GPU, ie. the decompressing of the video / blob of data does not happen on the GPU.

To print a list of video output drivers accessible to mpv

```shell
mpv --vo=help
```

> On macOs put `vo=gpu` in `~/.config/mpv/mpv.conf`

To print a list of hardware, ie. GPU accelerated decoding codecs

```shell
mpv --hwdec=help
```

> On macOS put `hwdec=videotoolbox` in `~/.config/mpv/mpv.conf`

> Running mpv on Linux, and using hardware acceleration will obviously require different settings. 🤷

<a id="troubleshooting-mpv"></a>

### Troubleshooting mpv

<a id="mpv-tshoot-hw-decoding"></a>

#### Troubleshooting hardware decoding in mpv

To troubleshoot the below warning / error message on macOS add the below config settings.

```conf
Not trying to use hardware decoding: codec h264 is not on whitelist, or does not support hardware acceleration.
```

**mpv.conf** settings _macOS_ specific

```conf
vo=gpu
hwdec=videotoolbox
```

<a id="mpv-useful-links"></a>

### mpv Useful Links

- [online version of the mpv man page](https://jlk.fjfi.cvut.cz/arch/manpages/man/mpv.1)


<a id="working-with-vlc"></a>

## Working with VLC

To start **vlc** with logging

```shell
vlc --verbose=2 --file-logging --logfile=/path/to/vlc.log
```

<a id="useful-links"></a>

## Useful Links

- [ScreenStudio](http://screenstudio.crombz.com/)
> ScreenStudio requires JRE >= 8.0 😬
- [kap](https://github.com/wulkano/kap)

<a href="todos"></a>

## TODOs
