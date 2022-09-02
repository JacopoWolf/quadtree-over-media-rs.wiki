# quadtree-over-media-rs wiki!

```
USAGE:
    quadtree-over-media [OPTIONS] --input <IMAGE> --output <IMAGE>
```

* `-i, --input <IMAGE>` <br>
Input media. Can be any supported image.

* `-o, --output <IMAGE>` <br>
Output media. Preferred optimizable formats are .jpg and .png

### quads calculation

* `--min-depth <MIN_DEPTH> [default: 4]` <br>
Minimun number of iterations that will always be calculated.
            
* `--min-quad-size <MIN_QUAD_SIZE> [default: 3,3]` <br>
The minimum allowed size of a quad, the iterations stop if this size is reached. <br>
Accepts any two number `x` `y` separated by an ascii
punctuation character, ie: `[23,12]` `{55;56}` `4-2` `007=6`

* `-t, --treshold <COLOR> [default: rgba(10,10,10,255)` <br>
The maximum color difference between quadrants. <br>
A quadrant is split if the color difference is above this value 
ie: _MAX(avgcolor)-MIN(avgcolor) > threshold_ <br> a value of
`0000` will always split, a value of `FFFF` will never split. 
For example if you want to split only on the Alpha channel use `FFF0`

### image drawing
* `--no-drawover` <br>
Create the OUTPUT as a new image, without drawing over a copy of INPUT media.
* `--fill` <br>
Fill the quads with the relative average color value. <br>
Implies _--no-drawover_

* `--fill-with <IMAGE>` <br>
The image used to fill the quads. <br>
Implies _--no-drawover_ and _--fill_

* `-b, --background <COLOR>` <br>
When a new image is drawn this will be the backround color. <br>
Used when _--no-drawover_ is specified.

* `-c, --color <COLOR> [default:"deeppink"]` <br>
The color of the lines defining the quads.

* `--filter-gt <COLOR>` <br>
Draw a quad only if the quad's average color is greater than this value
* `--filter-lt <COLOR>` <br>
Draw a quad only if the quad's average color is less than this value

* `--output-quality <OUTPUT_QUALITY>`
`[possible values: default, min, max]` <br>
The quality of the output image, currently supported only for .png and .jpeg formats.

##### Notes
* `COLOR` is any valid css color, in rgb or rgba format. See [csscolorparser](https://crates.io/crates/csscolorparser)


