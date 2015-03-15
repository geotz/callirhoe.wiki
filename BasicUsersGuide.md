# Basic usage #

## Classic layout ##

The 'classic' layout is the default layout.
So let's start by taking a look at the default calendar generated:

`$ callirhoe default.pdf`

Click on [this link](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default.pdf) to get the generated file, here is a screenshot of it:
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-pdf.png)

Same as above, but in landscape mode (3x4). To me, it looks better, for printing. But for screen viewing, you will have to rotate the page in your pdf viewer.

`$ callirhoe --landscape default-landscape.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-landscape-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-landscape-pdf.png)

To create a rotated pdf appropriate for screen viewing, you have to specify a pseudo-a4 page with
width > height. The shortcut "a4w" becomes handy (see the program arguments documentation for more information).

`$ callirhoe --paper=a4w --rows=3 default-rot.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-rot-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-rot-pdf.png)

How about rainbow color style and sloppy geometry?

`$ callirhoe --paper=a4w --rows=3 -s rainbow -g sloppy default-rot-sloppy.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-rot-sloppy-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-rot-sloppy-pdf.png)

Curious about plain black & white style?

`$ callirhoe --paper=a4w --rows=3 -s bw default-bw.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-bw-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/default-bw-pdf.png)

## Bars layout ##

Now add option -t bars to the examples above, to enable "bars" layout. Bars is using by default 2 rows.

`$ callirhoe -t bars bars.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-pdf.png)

Or rotated (landscape):

`$ callirhoe --paper=a4w -t bars --rows=1 bars-rot.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-rot-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-rot-pdf.png)

Maybe disable shadows and try smaller padding. And let's use the rainbow color style:

`$ callirhoe --paper=a4w -t bars --rows=1 --padding=0.5 --no-shadow -s rainbow bars-rot-pad.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-rot-pad-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-rot-pad-pdf.png)

Or just use plain bw style:

`$ callirhoe --paper=a4w -t bars --rows=1 -s bw bars-bw.pdf`
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-bw-pdf.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/bars-bw-pdf.png)


## Sparse layout ##

Sparse layout is similar to bars layout but gives a more flat look and may also consume more space.
Note that you should use the _bw\_sparse_ style with this layout.

`$ callirhoe --paper=a4w -t sparse -s bw_sparse --cols=6 sparse-rot.pdf`

Since we ask for 6 months/page,  we get a 2-page pdf file for the whole year:
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/sparse-rot-pdf-0.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/sparse-rot-pdf-0.png)
![https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/sparse-rot-pdf-1.png](https://raw.githubusercontent.com/wiki/geotz/callirhoe/images/basic/sparse-rot-pdf-1.png)