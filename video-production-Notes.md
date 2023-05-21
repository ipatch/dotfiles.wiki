
## Contents

<a id="contents"></a>

- [Working with Aspect Ratios](#working-with-aspect-ratios)
- [Working with Blender as a Video Editor](#working-with-blender-video-editor)
- [Avidemux](#avidemux)
- [ffmpeg](#ffmpeg)
- [Working with mpv](#working-with-mpv)
- [Working with mkv files](#working-with-mkv-files)
- [Useful Links](#useful-links)
- [TODOs](#todos)

## Working with Aspect Ratios

<a id="working-with-aspect-ratios"></a>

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


## Working with Blender as a Video Editor

<a id="working-with-blender-video-editor"></a>

Blender can be used not only as a 3D animation / modeling program but also has support for editing video based files, ie. raw mpeg files, DVD mpeg 2 files, and so on.

Blender stores its configuration directory, ie. **Blender** in different paths based on the system that Blender is running on, ie. if running Blender on macOS as a standard user, then Blender will store its configuration files in `$HOME/Library/Application\ Support/Blender`, whereas on most GNU+Linux distros, Blender will store it's configuration directory / files in `$XDG_CONFIG_HOME`, ie. `$HOME/.config/Blender`.


## Working with Avidemux

<a id="avidemux"></a>

In short, avidemux is a great lightweight utility for trimming the beginning and ending of a a video clip / movie, ie. if one has recorded a screencast using OBS, and wants to remove the first and end three seconds of the clip avidemux is a decent tool for the job.


## ffmpeg

<a id="ffmpeg"></a>

To install ffmpeg with all the goodies 🍩 🥃 🍪

```shell
brew install ffmpeg --with-tools --with-fdk-aac --with-libvpx --with-x265 --HEAD
```

##

### ffmpeg / using ffmpeg for screen casting

- general best practices for a smooth multimedia _video_ & _audio_ editing experience.
  - try to use a _intraframe_ codec as opposed to using a codec with long GOPs _Group of Pictures_
  - x264 can be recorded losslessly using a `-crf 0` setting when running the _ffmpeg_ command
  - some other codecs decent for video editing are ProRes from Apple, and DNxHD from Avid

**TL;DR** 

ffmpeg is an awesome solution for doing screen casting on macOS, however it does require a lot of patience and effort to get setup.

After running concurrent processes to record the screen and mic simultaneously the streams will more than likely need to be combined to produce a single media file of the screen cast.

```shell
ffmpeg -i video-input.mkv -i audio-input.aac \
-c:v copy -c:a copy media-file-output.mkv
```

> The above command will take the two input files and merge the streams into a single container **mkv** file.

#### ffmpeg > screen casting > useful links

- [**video.stackexchange** my little info dump 💩](https://video.stackexchange.com/a/29005/26843)
- [ffmpeg.org capturing your desktop/ screen recording](https://trac.ffmpeg.org/wiki/Capture/Desktop)
- [ffmpeg.org #4437 macOS AVFoundation issue](https://trac.ffmpeg.org/ticket/4437)
- [ffmpeg.org #4437 mailing list](http://ffmpeg.org/pipermail/ffmpeg-devel/2015-August/177845.html)
- [ffmpeg.org #4437 git patch](https://trac.ffmpeg.org/attachment/ticket/4437/avf.patch)
- [**stackexchange** capture mouse cursor & clicks](https://video.stackexchange.com/a/17197/26843)
- [**stackexchange** ffmpeg merge audio video into single file](https://superuser.com/a/277667/148584)
- [**github** > gist > ffmpeg settings for YT recordings](https://gist.github.com/mikoim/27e4e0dc64e384adbcb91ff10a2d3678)
- [**google** _Official_ recommended settings for YT recordings](https://support.google.com/youtube/answer/1722171?hl=en)
- [**wikipedia** chroma sub sampling **yuv420p**](https://en.wikipedia.org/wiki/Chroma_subsampling#4:2:0)

#### ffmpeg > screen recording > TODOs

- [ ] watch the following youtube [video](https://www.youtube.com/watch?v=mEV2O8C272g)

### ffmpeg > hardware acceleration _macOS_

**TL;DR**

❗️ **NVENC** & **NVDEC** are not compatible with macOS ⌘

Kindof went down a rabbit hole reading about hardware acceleration for Nvidia GPUs for encoding and decoding common encoders such h264 on macOS using hardware acceleration.  In short, as far as I can tell **videotoolbox** is the only API compatible with ffmpeg on macOS.  If running Linux or Windows the native **NVENC/NVDEC** can be used to encode / decode h264/hevc streams.

> A compatible Nvidia GPU will be required for performing hw encoding or decoding

Wanted to see if it's even possible to compile NVENC/NVDEC on macOS to experiment if I could use the native **NVENC/NVDEC** on macOS, in short **no**.  the ffmpeg guys / gals have separated the Nvidia headers required for using **NVENC/NVDEC** into a separate git repo.

```shell
https://git.videolan.org/git/ffmpeg/nv-codec-headers.git
```

The `make` and `make install` process will successfully run without issues, but **ffmepg** will not be able to compile using the `--enable-nvenc` compile time flag due to headers referencing addtional headers that system OS specific to Windows and Linux, ie. `features.h` does not appear to be a valid header file on macOS.

The experiemntal command I tried to use to compile **ffmpeg** on macOS with **NVENC**,

```shell
./configure --enable-nonfree --enable-cuda-nvcc --enable-libnpp \
--extra-cflags=-I/usr/local/cuda/include
--extra-ldflags=-L/usr/local/cuda/lib --toolchain=llvm-cov
```

The above configure command will eventually fail when it tries to import / include the `features.h` file.

On a side note **Cuda** can still be used on macOS along with the Nvidia web drivers for performing GPU related tasks such as **machine learning**

To get info about the GPU

```shell
cd /Developer/NVIDIA/CUDA-10.1/samples/1_Utilities/deviceQuery
echo "compile the app"
make
echo "run, to get diagnostic info about GPU"
./deviceQuery
```

##

#### ffmpeg > Nvidia hardware acceleration > useful links

- [ffmpeg hw accel info](https://trac.ffmpeg.org/wiki/HWAccelIntro)
- [**github** nvenc encode / decode patch for multile GPU support](https://github.com/keylase/nvidia-patch)
- [**nvidia** _nvidia codec sdk_](https://developer.nvidia.com/nvidia-video-codec-sdk)

### ffmpeg, going from idiot iphone recording to animated gif

> hold on to your butts 🦖

"I shoot iphone videos, I like iphone videos", and for nobody's fault but mine I tend to forget or find it easier to hold the phone in portrait mode, (i know ...i'm lame).  There's plenty of YT tuts about fuzzing the corners to remove the black bars from the video to and not distort the video for YT.  That's not what I'm aiming for, I'd rather _crop the unnecessary parts of the video_, _scale the video to a more appropriate size while preserving the aspect ratio_ of the framed / cropped elements in the original recording. A combination of **Shotcut** plus **ffmpeg** can be used to _crop_, _encode_, _reencode_, and convert an iphone recording to a sizable animated gif for upload to github to aid in further describing an issue.

An [example](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/issues/169) of a gif I uploaded to complement an issue I responded to is located [here](https://github.com/bigtreetech/BIGTREETECH-TouchScreenFirmware/issues/169).  The gif demonstrates cropping of a portrait iphone recording (removing unnecessary parts of the video) while preserving aspect ratio. A useful aspect ratio calculator can be found [here](https://andrew.hedges.name/experiments/aspect_ratio/).

From my experience in recording iphone videos in portrait mode, the video is recorded with an aspect ratio of **1.78** and a resolution of **1920** x **1080**. Now the resolution may be a bit miss leading but an iPhone does record a video in **1920** x **1080**, however it also adds a _metadata_ attribute of rotate video _90_ degrees which can been seen using `ffprobe`. So viewing the video on a device with a different aspect ratio, ie. a computer monitor, black bars will be added to the video during playback. (something I do not want contained in the final animated gif).

1. Use ffmpeg to detect the black bar regions of the original iphone portrait recording.

```shell
echo "example of detecting cropable regions of a portrait recording"
ffmpeg -i IMG_0042.MOV -vf cropdetect -f null -
```

- The cropped resolution will be printed towards the EOL of the output, in a `crop=[WIDTH]:[HEIGHT]:0:0` format.

2. Use **ffmpeg** to reencode the video with cropped regions, [more info](https://superuser.com/a/810524/148584)

```shell
ffmpeg -i IMG_0042.MOV -vf crop=[WIDTH]:[HEIGHT]:0:0 -c:a copy IMG_0042-cropped.mp4
```

The above command will change the **aspect ratio** and **resolution** of the video so it will not contain the black bars on the left and right side of the video.

<details>
<summary>📸</summary>

<!-- insert screen grab of first ffmpeg crop -->

![ffmpeg crop 01](https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/sg-01-ffmpeg-crop-01.png)

</details>

3. The newly cropped video can be brought into **Shotcut** and then a **crop** video filter can be applied to the video to frame only the important parts of the video.

> The frame region does not need to be a specific **resolution** or **aspect ratio**

Shotcut should pickup on the resolution of the video, and presently shotcut can use the same integer values for resolution and aspect ratio, ie. **1072** x **1920**.  Also if the final content is planned to be an animated **gif** then exporting the audio from the video is _optional_.  Shotcut will now output a framed video that should have a black bar on the top and bottom of the video.

<details>
<summary>📸</summary>

<!-- insert grab of shotcut window -->

![shotcut crop](https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/sg-02-shotcut-crop.png)


</details>

4. so once again we will use **ffmpeg** to remove the top and bottom black bars using the **cropdetect** feature of ffmpeg.

```shell
echo "detect cropped region"
ffmpeg -i IMG_0042-shotcut-cropped.mp4 -vf cropdetect -f null -
ffmpeg -i IMG_0042-shotcut-cropped.mp4 crop=[WIDTH:HEIGHT:NUM:NUM] -c:a copy IMG_0042-ffmpeg-crop-02.mp4
```

Now that the image is at a more managable size, and does **not** contain black borders it can be converted to a **gif** using **ffmpeg**

<details>
<summary>📸</summary>

<!-- insert scree grab of second ffmpeg crop -->

![ffmpeg second crop](https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/sg-03-ffmpeg-crop-02.png)

</details>

5. Convert cropped video to a **gif** using **ffmpeg**

```shell
echo "convert mp4 video to animated gif, and loop forever"
ffmpeg -t 3 -i IMG_0042-ffmpeg-crop-02.mp4 -vf "fps=10,scale=320:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1]paletteuse" -loop 0 IMG_0042.gif
```

<details>
<summary>📸</summary>

<!-- insert screengrab of final gif img -->

![ffmpeg convert mp4 to gif](https://raw.githubusercontent.com/wiki/ipatch/dotfiles/lib/sg-04-fin-gif.png)

</details>



##

### ffmpeg Examples

To transcode a video to **x264** from a prior codec such **XVID**

```shell
ffmpeg -i [input.avi] -c:v libx264 -crf 19 -preset slow -c:a aac -b:a 192k -ac 2 [output.mp4]
```

> - **[input.avi]** obviously refers to the media file to transcode
> - **-crf 19** quality of the output video, lower equals higher quality

#### ffmpeg examples / rotate, rotating video

```shell
echo "below example will reset the metadata info of an iphone recording to 0"
ffmpeg -i input.mp4 -c copy -metadata:s:v:0 rotate=0 output.mp4
```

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

To transcode an audio file from one codec to another, ie. Microsoft WAV to mp3

```shell
ffmpeg -i input.wav -vn -ar 44100 -ac 2 -ab 192k -f mp3 output.mp3
```

To extract an audio stream from a _audio video interlieved_ file

```shell
ffmpeg -i input.avi -vn -acodec copy output.mp3
```

> The above command will NOT transcode the stream and keep the audio stream in the original codec.

To convert an audio file useful for working with Mozilla's **DeepSpeech**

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

> ⏱ In other words, this section describes a way one can spend an afternoon fucking around with a multimedia file to get a deeper understanding of the tools provided by **ffmpeg** and friends.

#### ffmpeg > ... > working with chapters

In short, **ffmpeg** supports working with chapters for **.mp4** files which allow for labeling a particular section a video file, and also allow for quickly jumping between different segments of a video file.  For more info [see](https://ffmpeg.org/ffmpeg-formats.html#Metadata-1)

#### ffmpeg > ... > extracting segments of a video file

ffmpeg provides utilites to extract a certain segment of a particular video file based on timecodes of the source video file, thus allowing to create a smaller segmenting video from the original file, ie. the source.  For more info [see](https://trac.ffmpeg.org/wiki/Seeking)

##### ffmpeg > ... > ... > Useful Command

```shell
ffmpeg -i [INPUT.file] -ss 00:42:42 -to 00:84:84 -vcodec copy -acodec copy -y [OUTPUT.file]
```

To extract / trim the first ten seconds of an audio clip

```shell
ffmpeg -ss 00 -t 10 -i [INPUT.aac] -acodec copy [OUTPUT.mp4]
```

#### ffmpeg > ... > combining video files

ffmpeg provides utilities for combining multiple video files useful if certain parts were extracted from a particular video file.  Also the segmented files can be combined in a single file without transcoding the output file thus allowing for lightning ⚡️ fast concatenation of files.  For more info, [see](https://trac.ffmpeg.org/wiki/Concatenate)

#### ffmpeg > distributed transcoding _shepherd_

[**shepherd**](https://github.com/martindisch/shepherd) is a tool written in rust that aims to split the encoding process across a series of hosts accessible on a network.

To use the `-c` flag with shepherd and associating a network hots by a name other than an IP address more than likely the local `/etc/hosts` file will need to be edited on the local machine starting the shepherd command.

### ffmpeg > Useful Links

- [**superuser** convert 10-bit h.265 _hevc_ to 8-bit h.264 using fffmpeg](https://superuser.com/questions/1380946/how-do-i-convert-10-bit-h-265-videos-to-h-264-without-quality-loss)
- [**stackoverflow** rotating a portrait video by adjusting metadata](https://stackoverflow.com/a/22802402/708807)
- [Working with AV1 and ffmpeg](https://evilmartians.com/chronicles/better-web-video-with-av1-codec)
- [CRF Guide](https://slhck.info/video/2017/02/24/crf-guide.html)
- [**Nvidia.com** > decode / encode matrix](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix)

<a id="working-with-shotcut"></a>

## Working with Shotcut NLA Video Editor

### Working with audio in Shotcut

When working with audio in shotcut try and get the audio tracks as close to **0db** without going into the positive db or else the audio with begin to distort going over **0db**


##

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

Quick note, [**videotoolbox**](https://developer.apple.com/documentation/videotoolbox) is Apple's implementation for macOS to interface with a GPU to peform common video tasks on the GPU as opposed to a CPU, that said, **videotoolbox** API is relevant for *nix or Windows, but if a Nvidia GPU is present Nvidia provides **nvenc** for GPU's ≥ to Keepler for using a GPU for video related tasks.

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

- [choosing the right codec for video editing, blog.frame.io](https://blog.frame.io/2017/02/15/choose-the-right-codec/#codec-edit)
- [mpv issue i opened about recording streaming playback](https://github.com/mpv-player/mpv/issues/7275)
- [kap](https://github.com/wulkano/kap)

<a id="todos"></a>

## TODOs
