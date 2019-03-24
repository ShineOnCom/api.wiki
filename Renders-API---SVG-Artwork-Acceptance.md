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