<a id="contents"></a>

## Contents

- [Working with digital cameras](#working-with-digital-cameras)
- [Working with Inkscape](#working-with-inkscape)
- [Gimp](#gimp)
- [ImageMagick](#imagemagick)
  - [ImageMagick **Useful Links**](#imagemagick-useful-links)
- [Useful Links](#useful-links)
- [TODOs](#todos)

<a id="working-with-digital-cameras"></a>

## Working with digital cameras

### iPhone 6

The iPhone 6 includes a 8 megapixel camera on the back side of the phone. When the phone is held in the vertical position it takes a picture with a aspect ratio of **3 : 4** with ~ 2448 pixels wide by 3246 pixels high.

#### Useful Links

- [aspect ratio calculator](https://andrew.hedges.name/experiments/aspect_ratio/)
- [megapixel to image res calculator](https://www.pointsinfocus.com/tools/megapixels-to-image-resolution-calculator/)

<a id="working-with-inkscape"></a>

## Working with Inkscape

<a id="working-with-layers-in-inkscape"></a>

### Working with Layers in Inkscape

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
