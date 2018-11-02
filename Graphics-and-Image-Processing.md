<a id="contents"></a>

## Contents

- [ffmpeg](#ffmpeg)
- [Gimp](#gimp)
- [ImageMagick](#imagemagick)
  - [ImageMagick **Useful Links**](#imagemagick-useful-links)
- [Useful Links](#useful-links)
- [TODOs](#todos)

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

<a id="gimp"></a>

## GIMP

GIMP supports custom paths for scripts

![gimp-script-path](https://i.imgur.com/9ZX0FXX.png)

Per the GIMP documentation on the **gimp.org** website, GIMP supports a per user configuration file, ie. a RC file in

```conf
$HOME/.gimp-2.[MINOR_VERSION]/gimprc
```

<strong>Ex</strong>

```conf
$HOME/.gimpr-2.10/gimprc
```

The GIMP scripts, **.scm** contained within this dotfiles repo are contained within `$HOME/.config/GIMP/2.10/scripts/`

<a id="imagemagick"></a>

## ImageMagick

<a id="imagemagick-useful-links"></a>

### ImageMagick Useful Links

- [Creating a round image from a rectangle](https://stackoverflow.com/a/999563/708807)

<a id="imagemagick-useful-links"></a>

## Image Magick Useful Links

- [scotch.io - Animating Elements Along SVG Paths](https://scotch.io/tutorials/animating-elements-along-svg-paths-introducing-pathslider)
- [codepen.io - Animated SVG Avatar](https://codepen.io/dsenneff/pen/QajVxO)
- [codesandbox.io - Animated Hamburger menu](https://codesandbox.io/s/k2x7l5jy27?from-embed)
- [medium.com - _Math & Design_](https://medium.freecodecamp.org/using-ancient-mathematics-to-enrich-your-design-skills-ac360a83d297)
- [medium.com - _Design Cheatsheet_](https://medium.com/sketch-app-sources/design-cheatsheet-274384775da9)
- [Ant.design](https://ant.design/)
- [medium.com - _CSS_ Stunning hover effects](https://blog.prototypr.io/stunning-hover-effects-with-css-variables-f855e7b95330)
- [20 best sites to download vectors](https://dcrazed.com/websites-download-free-vector/)
- [flaticon.com](https://www.flaticon.com/)

<a id="todos"></a>

## TODOs

- [ ] review useful links
