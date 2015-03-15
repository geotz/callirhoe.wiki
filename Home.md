### pdf calendar creator, pdf calendar maker, photo calendar maker ###

**Callirhoe** is a calendar application written in Python that creates high quality calendars in vector (pdf) or raster (png) formats using the [Cairo](http://www.cairographics.org/) graphics library. It is a _programming environment_  where each calendar template is valid
Python code, giving the user ultimate flexibility. A high-level [library](http://wiki.callirhoe.googlecode.com/git/epydoc/index.html) for calendar rendering is provided, as well as a powerful command-line client.

<a href='Hidden comment: 
<font color="red">transition svn→git in progress -- some links may be dead

Unknown end tag for &lt;/font&gt;


'></a>
**latest version is 0.4.1**:
Download [callirhoe-0.4.1.7z](http://wiki.callirhoe.googlecode.com/git/releases/callirhoe-0.4.1.7z) or [clone it](https://code.google.com/p/callirhoe/source) with git. Arch linux users, see [AUR](https://aur.archlinux.org/packages/callirhoe/).

| [![](http://wiki.callirhoe.googlecode.com/git/images/shot0.png)](https://code.google.com/p/callirhoe/wiki/DownloadableCalendars) | ![![](http://wiki.callirhoe.googlecode.com/git/images/shot1.png)](http://wiki.callirhoe.googlecode.com/git/images/ubuntuphotos.jpg) | [![](http://wiki.callirhoe.googlecode.com/git/images/shot2.png)](https://code.google.com/p/callirhoe/wiki/DownloadableCalendars) |
|:---------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------|

**Current features**
  * high quality vector graphics with alpha (translucency) support
  * pdf (vector) or png (raster) output
  * impressive [photo calendars](http://wiki.callirhoe.googlecode.com/git/images/ubuntuphotos.jpg) with translucent overlays, partial list of features:
    * **optimal** calendar placement with **minimal-entropy overlap**! (see [tutorial](PhotoGuide.md))
    * maximal-entropy cropping (aka **smart-crop**) then minimal-entropy overlay also supported ;)
    * multi-threaded operation for efficiently handling large photo collections...
    * photo shuffling etc.
  * classical matrix or bar layouts, symmetric and asymmetric
  * holiday support (programmable)
    * Catholic & Orthodox Easter based holidays, Greek name days
  * multiple languages (Greek, English, French, German, Turkish, ...)
  * complete programming environment:
    * [fully documented](http://wiki.callirhoe.googlecode.com/git/epydoc/index.html) code (epydoc)
    * multiple layouts (tiles, bars, sparse, weekly, monthly, annual, bi-annual...)
    * fully customizable (colors, fonts, etc.)

**Upcoming features**
  * svg output
  * multiple data sources (ics files, CalDAV, Google Calendar...)

You're **more than welcome** to send me styles, color themes, translations...

  * **[examples with screenshots](BasicUsersGuide.md)** (Basic users' guide wiki page)
  * **[examples with photos](PhotoGuide.md)** (Photo guide wiki page)
  * **[pre-generated pdf](DownloadableCalendars.md)** calendars in a variety of styles to download
  * [more examples](#Examples.md) (command-line)

|![http://wiki.callirhoe.googlecode.com/git/images/mat1.png](http://wiki.callirhoe.googlecode.com/git/images/mat1.png)|asymmetric boxes, with shadows|
|:--------------------------------------------------------------------------------------------------------------------|:-----------------------------|
|![http://wiki.callirhoe.googlecode.com/git/images/mat2.png](http://wiki.callirhoe.googlecode.com/git/images/mat2.png)|more colorful, sloppy, but symmetric (note the empty lines); also, font rotation sucks a little  due to hinting and low res; in higher res, or in pdf, it looks as it should ;)|
|![http://wiki.callirhoe.googlecode.com/git/images/mat3.png](http://wiki.callirhoe.googlecode.com/git/images/mat3.png)|no colors, neither shadows, asymmetric|

|![http://wiki.callirhoe.googlecode.com/git/images/bar1.png](http://wiki.callirhoe.googlecode.com/git/images/bar1.png)|![http://wiki.callirhoe.googlecode.com/git/images/bar2.png](http://wiki.callirhoe.googlecode.com/git/images/bar2.png)|![http://wiki.callirhoe.googlecode.com/git/images/bar3.png](http://wiki.callirhoe.googlecode.com/git/images/bar3.png)|![http://wiki.callirhoe.googlecode.com/git/images/bar4.png](http://wiki.callirhoe.googlecode.com/git/images/bar4.png)|
|:--------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|
|asymmetric|symmetric|asymmetric, bw|sparse|

### And some [ImageMagick](http://www.imagemagick.org/) post-processing ###
...for those who prefer it old-school ;)

|![http://wiki.callirhoe.googlecode.com/git/images/bar1f.png](http://wiki.callirhoe.googlecode.com/git/images/bar1f.png)|![http://wiki.callirhoe.googlecode.com/git/images/mat1f.png](http://wiki.callirhoe.googlecode.com/git/images/mat1f.png)|
|:----------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|

## Examples ##

  * Create a calendar of the current year (by default in a 4x3 grid):
> > `$ callirhoe my_calendar.pdf`
  * Same as above, but in landscape mode (3x4) (for printing):
> > `$ callirhoe --landscape my_calendar.pdf`
  * Landscape via rotation (for screen):
> > `$ callirhoe --paper=a4w --rows=3 my_calendar.pdf`

  * Let's try with bars instead of boxes:
> > `$callirhoe -t bars my_calendar.pdf`
  * In landscape mode, one row only looks quite good:
> > `$ callirhoe -t bars --landscape --rows=1 my_calendar.pdf`
  * How about a more flat look?
> > `$ callirhoe -t sparse -s bw_sparse --rows=1 --cols=3 my_calendar.pdf`

  * Calendar of 24 consecutive months, starting from current month:
> > `$ callirhoe 0:24 0 my_calendar.pdf`

  * Create a 600-dpi PNG file so that we can edit it with some effects in order to print an A3 poster:
> > `$ callirhoe my_poster.png --paper=a3 --dpi=600 --opaque`

  * Create a calendar as a full-hd wallpaper (1920x1080):
> > `$ callirhoe wallpaper.png --paper=-1920:-1080 --opaque --rows=3 --no-shadow -s rainbow-gfs`
  * and do some magic with ImageMagick! ;)
> > `$ convert wallpaper.png -negate fancy.png`


![http://c.statcounter.com/8154758/0/a4d8aee2/1/foo.gif](http://c.statcounter.com/8154758/0/a4d8aee2/1/foo.gif)