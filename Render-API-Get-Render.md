### GET `v1/renders/{render_id}`

### Example

#### GET `v1/renders/740`

```
{
    "render": {
        "id": 740,
        "developer_notes": [
            "The `dark_available`, `default_output_format`, `default_output_quality`, `default_output_width`, `layers`, `method`, `plain_image`, `zone` properties are deprecated."
        ],
        "make": null,
        "artwork": {
            "mask_src_url": "https://s3.amazonaws.com/path-to-cdn-file.png",
            "height": 960,
            "width": 960,
            "upload_min_height": 2000,
            "upload_min_width": 2000,
            "scope": "seller"
        },
        "artwork_areas": [],
        "created_at": "2019-05-07T18:25:21+00:00",
        "dark_available": false,
        "default": true,
        "default_output_format": "png",
        "default_output_quality": 85,
        "default_output_width": 1000,
        "default_position": 1000,
        "width": 1000,
        "height": 1000,
        "method": "simple",
        "zone": {
            "width": 556,
            "height": 556,
            "offset_x": "215.0000",
            "offset_y": "344.0000"
        },
        "layers": {
            "bottom_src": "https://s3.amazonaws.com/path-to-cdn-file.png",
            "top_src": "https://s3.amazonaws.com/path-to-cdn-file.png",
            "top_dark_src": null
        },
        "label": "snake-silver-straight-forward-buyer-upload-config-image",
        "published_at": "2019-05-07T18:29:28+00:00",
        "plain_image": false,
        "updated_at": "2019-05-07T18:30:42+00:00"
    }
}
```

### Artwork areas

`artwork_areas` is empty on a product with a single design, as above. On a product with more than one, such as the front and back of a double-sided ornament, it lists each one:

```
"artwork_areas": [
    {
        "key": "ornament-front",
        "name": "Bulb Ornament Front",
        "required": true,
        "width": 2240,
        "height": 2240
    },
    {
        "key": "ornament-back",
        "name": "Bulb Ornament Back",
        "required": false,
        "width": 2240,
        "height": 2240
    }
]
```

Use each `key` in the `artworks` object when you make a render. `width` and `height` are the pixel dimensions that area expects.

Only areas this render draws are listed. An area that is generated for you, such as a die-cut outline, never appears, because there is nothing to supply.
