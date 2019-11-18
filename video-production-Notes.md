<a id="contents"></a>

## Contents

- [Working with Aspect Ratios](#working-with-aspect-ratios)
- [Working with Blender as a Video Editor](#working-with-blender-video-editor)
- [Avidemux](#avidemux)
- [ffmpeg](#ffmpeg)
- [Working with mpv](#working-with-mpv)
- [Working with mkv files](#working-with-mkv-files)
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

<a id="working-with-blender-video-editor"></a>

## Working with Blender as a Video Editor

Blender can be used not only as a 3D animation / modeling program but also has support for editing video based files, ie. raw mpeg files, DVD mpeg 2 files, and so on.

Blender stores its configuration directory, ie. **Blender** in different paths based on the system that Blender is running on, ie. if running Blender on macOS as a standard user, then Blender will store its configuration files in `$HOME/Library/Application\ Support/Blender`, whereas on most GNU+Linux distros, Blender will store it's configuration directory / files in `$XDG_CONFIG_HOME`, ie. `$HOME/.config/Blender`.

<a id="avidemux"></a>

## Working with Avidemux

In short, avidemux is a great lightweight utility for trimming the beginning and ending of a a video clip / movie, ie. if one has recorded a screencast using OBS, and wants to remove the first and end three seconds of the clip avidemux is a decent tool for the job.

<a id="ffmpeg"></a>

## ffmpeg

To install ffmpeg with all the goodies 🍩 🥃 🍪

```shell
brew install ffmpeg --with-tools --with-fdk-aac --with-libvpx --with-x265 --HEAD
```

### ffmpeg Examples

To transcode a video to **x264** from a prior codec such **XVID**

```shell
ffmpeg -i [input.avi] -c:v libx264 -crf 19 -preset slow -c:a aac -b:a 192k -ac 2 [output.mp4]
```

> - **[input.avi]** obviously refers to the media file to transcode
> - **-crf 19** quality of the output video, lower equals higher quality

To rotate a video using **ffmpeg**, ie. rotate a video recorded in _portrait_ mode via an iOS device to _landscape_ ie. more suitable for watching on YouTube.

- **method 1** should not reencode video but rather fill unused space with black bars.

    ```shell
    ffmpeg -i [input.mov] -metadata:s:v rotate="90" -codec copy [output.mov]
    ```

    > ❗️ the `"transpose=[0,1,2,3]"` _options_ have since been deprecated, and it more suitable to use `"transpose=[cclock_flip,clock,cclock,clock_flip]"`

- **method 2** should reencode the video but the video **not** contain blackbars

    ```shell
    ffmpeg -i [input.mov] -vf "transpose=cclock" [output.mov]
    ```

    > ❗️ the above cmd will reencode both the audio and video, ⌚️ that said, the audio can be copied without reencoding as we only need to rotate the video.

    ```shell
    ffmpeg -i [input.mov] -vf "transpose=cclock" -c:a copy [output.mov]
    ```

To transcode a x265 HEV1 encoded video file

```shell
ffmpeg -i input.MOV \
-filter:v scale=1280:-1 -r 30 -c:v libx265 \
-crf 21 -c:a aac -b:a 128k -f mp4 -pix_fmt yuv420p \
-tag:v hvc1 -movflags faststart output.mp4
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
ffmpeg -i input.avi -vn -acodec copy output.mp3
```

> The above command will NOT transcode the stream and keep the audio stream in the original codec.

To convert a audio file useful for working with Mozilla's **DeepSpeech**

```shell
ffmpeg -i [INPUT.aac] -acodec pcm_s16le -ac 1 -ar 16000 [OUTPUT.wav]
```

> The above **ffmpeg** command will take a aac input file and convert it to 16bit 16khz mono channel WAV file useful for working with Mozilla's **DeepSpeech** project.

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

<a id="ffmpeg-quickly-recording an audio stream"></a>

### ffmpeg _Quickly recording an audio stream_

A use case that I have quickly come across is being able to record an audio stream playing through the system audio on macOS, ie. when I listen to a YouTube stream in my terminal using **mpv**.  Ideally I would want to record the audio stream in it's native codec to avoid real-time or transcoding on the fly to minimize CPU usage when recording a stream.  **ffmpeg** is a great tool for recording audio via the command line.

To list available sources that **ffmpeg** can record from on macOS

```shell
ffmpeg -f avfoundation -list_devices true -i ""
```

To list available capture devices on different OS's such as Windows or Linux [see](https://trac.ffmpeg.org/wiki/Capture/Desktop)

After displaying the capturing devices use **ffmpeg** to select a capture device and begin recording the stream from the system audio.

For my particular use case **mpv** decodes YouTube live streams on macOS using an aac audio codec, so I would want to record the stream using an aac codec on my system.  Also, as opposed to recording the output of the speakers playing the audio, which would be a "turrible" idea, I route my audio through app known as **Background Music** on macOS which is quite magical 🕴 to say the least, so I'm able to record the audio stream being funneled into Background Music using **ffmepg** with minimal to no audio degredation.

To capture only audio being streamed through **Background Music**

```shell
ffmpeg -f avfoundation -i ":0" /path/to/recording.aac
```

> ffmpeg will require a known audio file extension in order to capture the audio.

<a id="ffmpeg-overhauling"></a>

### ffmpeg > overhauling a multimedia file, ie. an .mp4

> In other words this section describes a way one can spend an afternoon fucking around with a multimedia file to get a deeper understanding of the tools provided by **ffmpeg** and friends.

#### ffmpeg > ... > working with chapters

In short, **ffmpeg** supports working with chapters for **.mp4** files which allow for labeling a particular section a video file, and also allow for quickly jumping between different segments of a video file.  For more info [see](https://ffmpeg.org/ffmpeg-formats.html#Metadata-1)

#### ffmpeg > ... > extracting segments of a video file

ffmpeg provides utilites to extract certain a segment of a particular video file based on timecodes of the source video file, thus allowing to create a smaller segmenting video from the original file, ie. the source.  For more info [see](https://trac.ffmpeg.org/wiki/Seeking)

##### ffmpeg > ... > ... > Useful Command

```shell
ffmpeg -i [INPUT.file] -ss 00:42:42 -to 00:84:84 -vcodec copy -acoded copy -y [OUTPUT.file]
```

#### ffmpeg > ... > combining video files

ffmpeg provides utilities for combining multiple video files useful if certain parts were extracted from a particular video file.  Also the segmented files can be combined in a single file without transcoding the output file thus allowing for lightning ⚡️ fast concatenation of files.  For more info, [see](https://trac.ffmpeg.org/wiki/Concatenate)

### ffmpeg > Useful Links

- [Working with AV1 and ffmpeg](https://evilmartians.com/chronicles/better-web-video-with-av1-codec)
- [CRF Guide](https://slhck.info/video/2017/02/24/crf-guide.html)
- [**Nvidia.com** > decode / encode matrix](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix)

<a id="working-with-mpv"></a>

## Working with mpv

To play a audio & video file, but **not** play the video portion of the file, ie. just decode and play the audio portion of the file.

```shell
mpv --vid=no /path/to/media/file.{mkv,mp4}
```

### Quickly recording audio or video with mpv

To record the playback of a audio or video stream using mpv read below.

In short, I setup a couple of key bindings in my **input.conf** to quickly start recording mpv playback using the IPC protocol along with JSON to send a command to the active mpv process using a shell script.  The key binding in the **input.conf** calls the shell script which send a command which contains a JSON response which gets sent to mpv.  mpv then updates the flags / propterties for the current process.

Also the **set_property** and **get_property** can be sent to mpv directly using **echo** with **socot** to send JSON responses to the mpv socket.

> ❗️❗️❗️ **mpv** must be started with ipc socket mode enabled in order to use the above key bindings

### Useful Key Bindings for mpv

To control the volume output of the audio in mpv via CLI

<kbd>9</kbd> or <kbd>0</kbd>

To jump to the next & previous chapters in mpv

<kbd>PGUP</kbd>
<kbd>PGDWN</kbd>

> On a MBP _Macbook Pro_ use **fn** + arrow keys, ie.

<kbd>fn</kbd> + <kbd>↑</kbd>
<kbd>fn</kbd> + <kbd>↓</kbd>

For a more detailed list about key bindings [see](https://github.com/mpv-player/mpv/issues/99#issuecomment-18464656)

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

Quick note, **videotoolbox** is Apple's implementation for macOS to interface with a GPU to peform common video tasks on the GPU as opposed to a CPU, that said, **videotoolbox** API is relevant for *nix or Windows, but if a Nvidia GPU is present Nvidia provides **nvenc** for GPU's ≥ to Keepler for using a GPU for video related tasks.

> On macOS put `hwdec=videotoolbox` in `~/.config/mpv/mpv.conf` Running mpv on Linux, and using hardware acceleration will obviously require different settings. 🤷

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

<a id="working-with-mkv-files"></a>

## Working with MKV files

[**MKVToolNix**](https://mkvtoolnix.download/) provides great tools for working with the matroska container format for multimedia files.  It allows features such as adding additional subtitile tracks to existing **mkv** file.

## Working with OBS _Open Broadcaster Software_

> 🚨 When saving files with OBS while recording, set the container format to **mov** as opposed to **mp4** because **mp4** files are more corruptible if the recording fails, ie. the entire file can become trashed whereas **mov** does a better job in preserving the file.

### Twerking with OBS settings on a MBP _Macbook Pro_

The native resolution on my MBP is 2880 x 1800, so in order to make usable with YouTube I scale down to 1728 x 1080 which preserves the 2880 x 1800 aspect ratio of my mac's computer screen.

Also I scaled down the FPS from the native 60FPS to 30FPS to save on file size for outputting to YouTube.

<a id="useful-links"></a>

## Useful Links

- [ScreenStudio](http://screenstudio.crombz.com/)
> ScreenStudio requires JRE >= 8.0 😬
- [kap](https://github.com/wulkano/kap)

<a id="todos"></a>

## TODOs
