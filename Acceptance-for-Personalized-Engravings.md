Orders API - Personalized Engravings

> The following section discusses acceptance criteria of buyer personalized engravings with our Orders API.

Personalized engravings are our most popular up sell, and we highly recommend leveraging this offering within your own integration as it's only a couple extra steps and can mean lots of extra profits for your sellers.

## Font Specification

If you want to use a font other than `Tangerine` (the default) with your personalized engravings please make sure you [contact our api team](mailto:api@shineon.com) so they can take care of arrangements with our production team to have the font available.

## Checklist for API Partners

1. Use the corresponding engraving SKU listed in your SKUs dashboard. <sup>1</sup>
2. Add `properties` in your order's `line_items` array. <sup>2</sup>
    - Minimal: `engraving_line_1`
    - Complete: `engraving_line_1`, `engraving_line_2`, and `engraving_font` props
3. The default font is `Tangerine`, if you use something else, please supply the font to the ShineOn team.

### SKUs Dashboard <sup>1</sup>

> Use the corresponding SKU with personalized engraving or your engraving content will be ignored.

![API Partners Admin - SKUs Dashboard - Engraving](https://s3.amazonaws.com/shineon-cdn-public/api-partners-skus-dashboard-engraving.png)

### Sample request <sup>2</sup>

e.g.

```
{
  "order": {
      "source_id": 123456789,
      ...
      "line_items": [
        {
          "store_line_item_id": 1234,	
          "sku": "SO-751225",
          "quantity": 1,
          "name": "Personalized Circle Pendant - Luxury Necklace (Stainless) / Yes",
          "properties": {
            "print_url": "http://lorempixel.com/100/100/",
            "engraving_line_1": "Love you always",
	    "engraving_line_2": "Bob",
            "engraving_font": "Tangerine"
          },
        }
      ],
      ...
    }
}
```

## Checklist for OrderDesk Partners

If you're sending orders to ShineOn through OrderDesk. In addition to `print_sku` and `print_url` variations you add for ShineOn products, you may add `engraving_line_1`, `engraving_line_2` and `engraving_font`. 