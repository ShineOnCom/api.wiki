# Orders API / Renders API

> The following section discusses acceptance criteria for sending raster artwork to our Orders & Renders API. For information on SVG, [go here](https://github.com/ShineOnCom/api/wiki/Artwork-Acceptance-with-SVG-Format).

## A little knowledge on raster formats.

Some common raster formats are BMP, JPG, PNG. Raster formats work using a dot-matrix implementation for the purposes of visualizing computer graphics. So by definition, a raster format is a group of pixels that ultimately display something on your screen. 

Raster formats, used at the appropriate resolution can be very convenient for printing and laser etching photography and design artwork to a variety of products. JPG or PNG are the preferred format for artwork on ShineOn's print jewelry products. BMP is a raw format and file sizes can be massive, we don't recommend it as the large files are not convenient format for the web.

## Reasonable Resolution

Failure to supply artwork at a reasonable resolution can effect quality with a raster format.

e.g.

![Scaling Raster Images. Source: wikipedia](https://s3.amazonaws.com/shineon-cdn-public/raster-image-quality.png)

High is a relative word. In the print world, quality is explained as DPI or Dots per inch. Most print machines support at least 300dpi, or 300x300 dots per inch. Jewelry products at ShineOn, being a smaller items, do not require anything crazy to get good quality prints. Please check out product guides for suggested resolutions. In most cases, anything greater than 1000 pixels width and height is sufficient for our print machines and generating renders.

## Transparency

With jewelry products, in many cases, it's desirable to have the metal beneath your printed design to appear in the end product. This can be accomplished by provided an image that supports transparency (or an alpha layer). Acceptable formats that support an alpha layer are RGBA raster formats or in our case, PNG. Please suggest to your seller audience / designers to leverage PNG artwork when transparency is desirable.

## RGBA / CYMK

RGB is generally considered a "screen format". Light mixed with a degree of Red, Green and Blue display an image on your laptop screen, which was previously a dark panel.

In the case of printers, your typical display medium is a white canvas, so there no light being applied in combination with the colors because the medium is already white. Printers use an image space called CYMK or Cyan, Yellow, Magenta and Black. PROTIP for designers: Designs using this image space will make your "blues more blue" and JPG is the suggested format for that supports this color space. This color space may be specified in Adobe Photoshop by selecting `Menu > Image > Mode > CYMK Color`

![Photoshop CYMK Color Mode](https://s3.amazonaws.com/shineon-cdn-public/photoshop-cymk-color.png)
