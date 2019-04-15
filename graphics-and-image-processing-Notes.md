<a id="contents"></a>

## Contents

- [Recording terminal screencasts](#recording-terminal-screencasts)
- [Working with digital cameras](#working-with-digital-cameras)
- [Working with Inkscape](#working-with-inkscape)
- [Gimp](#gimp)
- [ImageMagick](#imagemagick)
  - [ImageMagick **Useful Links**](#imagemagick-useful-links)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="recording-terminal-screencasts"></a>

## Recording Terminal Screencasts

[**asciienma**](https://github.com/asciinema/asciinema) is a popular CLI utility for recording terminal based screencasts which becomes quite handy when describing and demoing different terminal based applications.

To record an ASCII screencast that can be later uploaded to [asciinema.org](https://asciinema.org/)

```shell
asciinema rec -i=2 /path/to/store/cast/file.json
```

To stop the recording

<kbd>control</kbd> + <kbd>d</kbd>

To convert the above recording to animated GIF, which useful when opening a GitHub issue, and you don't want to link to an external site, but rather show the usage behavior in the current issue page internally on GitHub.

```shell
cd /path/to/store/cast
docker run --rm -v $PWD:/data asciinema/asciicast2gif:latest -s 2 file.json file.gif
```

> The above GIF conversion command relies on some form of a docker daemon being accessible from the working computer.

If the animated GIF requires further editing then GIMP is a suitable solution for editing the individual frames of a GIF file.

A couple quick notes about editing a GIF in GIMP, when scrubbing the GIF playback using external Animation filter, <kbd>d</kbd> is used to step back a frame, and <kbd>f</kbd> is used to step forward a frame.  Also, to crudely playback an animation within GIMP itself, I set a custom keyboard shortcut of <kbd>v</kbd> to toggle the visibility of a layer, which can be used with the arrow keys to pseudo play animation in GIMP.  This is useful when deleting excess frames to make a terminal GIF cast more terse because the layer names will not correspond to the animation playback frames, which becomes annoying when trying to selectively delete erroneous frames / layers from an animated GIF.

<a id="working-with-digital-cameras"></a>

## Working with digital cameras

### iPhone 6

The iPhone 6 includes a 8 megapixel camera on the back side of the phone. When the phone is held in the vertical position it takes a picture with a aspect ratio of **3 : 4** with ~ 2448 pixels wide by 3246 pixels high.

<a id="digital-imaging-useful-links"></a>

#### Digital Imaging Useful Links

- [aspect ratio calculator](https://andrew.hedges.name/experiments/aspect_ratio/)
- [megapixel to image res calculator](https://www.pointsinfocus.com/tools/megapixels-to-image-resolution-calculator/)

<a id="working-with-inkscape"></a>

## Working with Inkscape [🔝](#contents)

Newer version of Inkscape provide a setting within the document properties to the document to the size of a rectangular outline of the largest object within the document.

File > Document Properties...

<a id="working-with-layers-in-inkscape"></a>

### Working with Layers in Inkscape

To crop the content of object / layer of that of another object within the same layer use,

<strong>Object</strong> -> <strong>Clip</strong> -> <strong>Set</strong>

> Make sure the object / layer to be clipped is selected **2nd**

[credit](https://www.youtube.com/watch?v=v-JxhF3D4No)

The easiest way I know to send the selected objects to a specific layer in Inkscape is to _cut_ ✂️ the  current selection  <kbd>ctrl+x</kbd> then select the desired layer and paste in the selection.

### Working with text in Inkscape

If text does not appear to render when viewing an svg in a web browser then try the following.

1. Select the text from the appropiate layer.
2. With the text object selected, Select the **Text** menu item, then select **Convert to Text**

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

<a id="useful-links"></a>

## Useful Links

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
