<a id="contents"></a>

## Contents

- [Working with Aspect Ratios](#working-with-aspect-ratios)
- [Avidemux](#avidemux)
- [ffmpeg](#ffmpeg)
- [Working with mpv](#working-with-mpv)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="working-with-aspect-ratios"></a>

## Working with Aspect Ratios

To calculate the aspect ratio of a screen given the resolution of a screen, ie. my MacBook Pro 2013; width = 1440 _pixels_ @ 2x | height = 900 _pixels_ @ 2x

1. Divide the width by the height

<strong>Ex</strong>

```conf
1440 / 900 = 1.6
```

```conf
16 / 10 = 1.6
```

Another way of saying the aspect ratio is that the screen is **16 by 10**

A decent video for calculating aspect ratios [here](https://www.youtube.com/watch?v=gl_8dYHR5H4)

<a id="avidemux"></a>

## Working with Avidemux

In short, avidemux is a great lightweight utility for trimming the beginning and ending of a a video clip / movie, ie. if one has recorded a screencast using OBS, and wants to remove the first and end three seconds of the clip avidemux is a great tool for this task, and does not transcode the video.

<a id="ffmpeg"></a>

## ffmpeg

To install ffmpeg with all the goodies 🍩 🥃 🍪

```shell
brew install ffmpeg --with-tools --with-fdk-aac --with-libvpx --with-x265 --HEAD
```

To transcode a x265 HEV1 encoded video file

```shell
ffmpeg -i input.MOV -filter:v scale=1280:-1 -r 30 -c:v libx265 -crf 21 -c:a aac -b:a 128k -f mp4 -pix_fmt yuv420p -tag:v hvc1 -movflags faststart output.mp4
```

To transcode a video from one container format to another, ie. from `.mkv` to `.mp4`

```shell
ffmpeg -i input.mkv -codec copy output.mp4
```

To transcode an audio file from codec to another, ie. Microsoft WAV to mp3

```shell
ffmpeg -i input.wav -vn -ar 44100 -ac 2 -ab 192k -f mp3 output.mp3
```

To extract an audio stream from a audio video interlieved file

```shell
ffmpeg -i input.avi -vn -acoded copy output.mp3
```

> The above command will NOT transcode the stream and keep the audio stream in the same codec.

To combine multiple video files into one output file

```shell
echo file file1.mp4 > list.txt
echo file file2.mp4 >> list.txt
echo file file3.mp4 >> list.txt
echo file file4.mp4 >> list.txt
```

Concatenate the files into one continuos file

```shell
ffmpeg -f concat -i list.txt -c copy output.mp4
```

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
