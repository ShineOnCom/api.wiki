# Renders API

> The following section discusses acceptance criteria for sending SVG artwork to our Renders API

## A little knowledge on SVG

SVG is a versatile vector based format that allows you to design artwork that can be scaled to any dimension without and quality degradation. This format is extremely desirable for laser engraving and other crafting with machines with impressive precision. 

From our experience at ShineOn, A common pattern in seller submitted SVG artwork is creating designs with custom textual content as part of the design.

### Caveats of font-specification using CSS in SVG

SVG, being a versatile format, supports specification of textual content and adding CSS properties to the XML elements in the SVG. Here is an example and a preview.

```
<svg xmlns="http://www.w3.org/2000/svg" width="1644.81" height="1338.93" viewBox="0 0 1644.81 1338.93">
  <defs>
    <style>
      .a {
        font-size: 261px;
        fill: #231f20;
        font-family: BacktoBlackDemo, Back to Black Demo;
      }
    </style>
  </defs>
  <text class="a" transform="translate(215.54 221.85)">My <tspan x="-213.88" y="313.2">Fantastic</tspan><tspan x="-160.25" y="626.4">Artwork</tspan><tspan x="-202.4" y="939.6">Example</tspan></text>
  <text x="-246.38" y="-627.54"/>  <text x="-246.38" y="-627.54"/></svg>
```

![My Fantastic Artwork Example (using css font)](https://s3.amazonaws.com/shineon-cdn-public/my-fantastic-artwork-example-using-css-font.svg)

### Caveats of font-specification using CSS in SVG (continued)

You have noticed in the XML for this SVG file, we specify a font called `BacktoBlackDemo`, if your computer does not have this font. The `My Fantastic Artwork Example` image probably is using some boring system default font your computer chose because don't have the fantastic `BacktoBlackDemo` font. 😢 

The reason why this use case is not desirable, is because when our servers generate your renders, they may not have the font you specified. As it's not possible for our servers to have every single font in existence, we aren't able to predictably generate renders that look correct.

### SVG artwork using `PATH` (most desirable)

The solution to this problem is directing your sellers / designers to first convert (export as) their SVG to PATH using Adobe Illustrator's `Convert to Outlines` option. This only takes a few seconds you'll be left with and SVG that is highly compatible with any machine that accepts the format to some degree.

### The same example above "Converted to Outlines" (PATH) XML and preview.

```
<svg xmlns="http://www.w3.org/2000/svg" width="1007.25" height="1226.86" viewBox="0 0 1007.25 1226.86">
  <defs>
    <style>
      .a {
        fill: #231f20;
      }
    </style>
  </defs>
  <title>my-fantastic-artwork-example-using-path</title>
  <g>
    <path class="a" d="M832.27,655.46a17.2,17.2,0,0,1,7.7-3.52,61.94,61.94,0,0,1,11.09-1.44,76.22,76.22,0,0,1,11.75.39,31,31,0,0,1,9.39,2.35c2.44,1.14,3.87,2.57,4.31,4.31s-.74,3.74-3.52,6q-14.62,12.27-26.62,31.19a267.83,267.83,0,0,0-21.28,41.37,347.06,347.06,0,0,0-15.53,47.24,422.67,422.67,0,0,0-9.39,48.94,326.94,326.94,0,0,0-2.87,46.07,183.38,183.38,0,0,0,4.17,38.88q3.91,17,11.75,27.54t19.57,11.61a4.3,4.3,0,0,1,3.53,1.83,4.65,4.65,0,0,1,.52,3.39A7.25,7.25,0,0,1,835,965a5.81,5.81,0,0,1-3.78,1.82q-21.4,2.35-35.76-5.61a59.74,59.74,0,0,1-23-22.83q-8.61-14.88-12-35.24a244.29,244.29,0,0,1-3.14-43.06A335.17,335.17,0,0,1,761.15,814q3.52-23.35,8.74-44.24a343.83,343.83,0,0,1,11.62-37.85q6.39-16.95,12.66-26.88-12.54,12.53-25.06,26.36t-24.8,28.19Q719.79,788.84,702,814.15q9.13,23.24,10.18,40.45a76.69,76.69,0,0,1-4.44,32.89q-5.47,14.1-15.39,22.45-8.88,6.78-18.28,6.78a20,20,0,0,1-6.78-1,9,9,0,0,1-2.48-.91c-1.31-.62-2.61-1.31-3.92-2.09a23.12,23.12,0,0,1-3.52-2.61,4,4,0,0,1-1.57-2.74q-6.26-13.85,7-45.94a183,183,0,0,1,11.75-23.49,219.22,219.22,0,0,0-11-27.67q-6.79-14.34-13.84-28.44-2.61,5.22-5.22,10.31t-5.48,10.3q-17.49,32.37-37.84,54.29a150.26,150.26,0,0,1-24,21,96.85,96.85,0,0,1-25,12.66,99.76,99.76,0,0,1-22.45,5.35,66.79,66.79,0,0,1-22.18-1.43,55,55,0,0,1-16.45-6.79A51.87,51.87,0,0,1,478.09,876a58.51,58.51,0,0,1-9.39-17.36A67.8,67.8,0,0,1,465,837.9a78,78,0,0,1,11-41.5,73.7,73.7,0,0,1,35.23-30.27q25.57-10.71,58.47-4.44a5.94,5.94,0,0,1,3.26,2,5.38,5.38,0,0,1,1.17,3.52c-.35,3-1.91,4.61-4.7,5q-17.49,2.08-29.62,9.66a61.84,61.84,0,0,0-19.18,18.14,65,65,0,0,0-10.18,45.8,47.21,47.21,0,0,0,7.7,19.45,29.63,29.63,0,0,0,15.14,11.61q9.26,3.13,21.66-.39t27.79-16.31a138.59,138.59,0,0,0,23-24.67q10.44-14.22,18.4-27.66t13-24q5.1-10.56,6.66-14-9.41-18-16.31-33.67t-8.49-29a81.62,81.62,0,0,1,2.35-30,56.73,56.73,0,0,1,12.53-22.7,36.73,36.73,0,0,1,12.27-9,30.53,30.53,0,0,1,13.57-2.74,9.35,9.35,0,0,1,2.87.52h.26q7.05,0,12,6.27,5.22,6.25,6.26,17.75t-1.82,27.14q-1.58,8.61-4.7,20.36T666.8,740l9.92,19.83q5.47,10.71,10.83,21.27t9.78,21.54q8.35-11.74,18.14-24.15t21-25.71q12-14.09,24.67-27.79t25.18-26.23q12.54-12.52,24.15-23.49T832.27,655.46Z" transform="translate(-246.37 -642.65)"/>
  </g>
  <TRUNCATED FOR SAKE OF BREVITY>
</svg>
```

![My Fantastic Artwork Example (using PATH)](https://s3.amazonaws.com/shineon-cdn-public/my-fantastic-artwork-example-using-path.svg)

## Optimal Seller User Experience

> There are a variety of ways we can work around these caveats and still provide a friendly user experience to the end user consuming the renders.

- In your app's product setup. Accept SVG format using the `accepts` attribute on your file upload input.
- After a seller attaches SVG artwork, upload it to your server (preferably asynchronously)
- On your server, validate the SVG (basic XML validation should do)
- On your server, detect usage of `font-family` ...
    - As simple as using a [strpos](https://php.net/manual/en/function.strpos.php) function or equivalent.
    - Or be fancy and convert the SVG to an object on your server and iterate for the attribute.
    - You could also get fancy and detect it with javascript.
- Once you determine the SVG using a `font-family` attribute ...
    - Invoke a call out / pop-up, "We noticed your SVG uses CSS to specify a font, please first convert to outlines using Adobe Illustrator, see our guide here (link to your help)"
- [Here An example guide on converting to outlines using Illustrator.](http://help.shineon.com/engraved-design-products-how-to/how-do-i-support-custom-fonts) Please help yourself and copy or make something better 😄 
