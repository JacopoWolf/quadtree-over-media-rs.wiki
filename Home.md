```
USAGE:
    quadtree-over-media [OPTIONS] --input <IMAGE> --output <IMAGE>
```

* `-i, --input <IMAGE>`

  Input media. Can be any supported image.

* `-o, --output <IMAGE>`

  Output media. Preferred optimizable formats are .jpg and .png

### quads calculation

* `--min-depth <MIN_DEPTH> [default: 4]`

  Minimun number of iterations that will always be calculated.
            
* `--min-quad-size <MIN_QUAD_SIZE> [default: 3,3]`

  The minimum allowed size of a quad, the iterations stop if this size is reached.
  Accepts any two number `x` `y` separated by an ascii punctuation character

  ie: `[23,12]` `{55;56}` `4-2` `007=6`

* `-t, --treshold <COLOR> [default: rgba(10,10,10,255)`

  The maximum color difference between quadrants.
  A quadrant is split if the color difference is above this value 
ie: _MAX(avgcolor)-MIN(avgcolor) > threshold_

  A value of `0000` will always split, a value of `FFFF` will never split. 
For example if you want to split only on the Alpha channel use `FFF0`

### image drawing
* `--no-drawover`

  Create the OUTPUT as a new image, without drawing over a copy of INPUT media.

* `--fill`

  Fill the quads with the relative average color value.

  Implies _--no-drawover_

* `--fill-with <IMAGE>`

  The image used to fill the quads. Can be combined with `--fill` to multiply the pixels of the image by the average color

  Implies _--no-drawover_

* `-b, --background <COLOR>`

  When a new image is drawn this will be the backround color.

  Used when _--no-drawover_ is specified (or implied)

* `-c, --color <COLOR> [default:"deeppink"]`

  The color of the lines defining the quads.

* `--filter-gt <COLOR>`

  Draw a quad only if the quad's average color is greater than this value

* `--filter-lt <COLOR>`

  Draw a quad only if the quad's average color is less than this value

* `--output-quality <OUTPUT_QUALITY> [possible values: default, min, max]`

  The quality of the output image, currently supported only for .png and .jpeg formats.

  min will output a lighter more compressed image, max will output an heavier image.

### Notes
* `COLOR` is any valid css color name, rgb, rgba or hex value. See [csscolorparser](https://crates.io/crates/csscolorparser)


