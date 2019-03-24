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
