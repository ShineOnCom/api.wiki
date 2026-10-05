- Providing Artwork
    - [Using URL](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#post-with-src-prop-the-specifies-attribute)
    - [Using Base64](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#post-with-attachment-prop-the-specifies-attribute-base64-encode-image-data)
    - [Using Random (for testing)](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#post-with-random-prop-chooses-a-random-placeholder-image)
    - [Using Artwork Areas (products with more than one design)](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#post-with-artworks-for-a-product-with-more-than-one-design)
- [Example request](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#example-request)
- [Bad Requests](https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render#bad-requests)

### POST `v1/renders/{render_id}/make`

Here are some examples of how you may structure the body of your POST request.

#### POST with `src` prop the specifies attribute

```
{
    "src": "https://picsum.photos/500/500",
}
```

#### POST with `attachment` prop the specifies attribute base64 encode image data.

This option is not recommended for larger images, it'll slow down your requests substantially.

```
{
    "attachment": "/9j/4AAQSkZJRgABAQEAYABgAAD/...",
}
```

#### POST with `random` prop chooses a random placeholder image

This option is purely for testing purposes.

```
{
	"random": 1
}
```

#### POST with `artworks` for a product with more than one design

A product such as a double sided ornament has an artwork area per design. Call `GET v1/renders/{render_id}` first: its `artwork_areas` field lists the areas this render draws, and each entry's `key` is what you send here.

```
{
	"artworks": {
		"ornament-front": "https://your-cdn/front.png",
		"ornament-back": "https://your-cdn/back.png"
	}
}
```

`artworks` can be sent on its own, as above, or alongside `src`. Sent alongside, `src` fills the first area and `artworks` fills the rest; a key naming the first area replaces `src` for it.

A key the render does not draw is ignored. An area that is generated rather than supplied, such as a die cut outline, is never listed and must not be sent.

#### POST with optional properties to override default behavior

```
{
	"src": "https://picsum.photos/500/500",
	"output_width": 500,
	"output_format": "jpg",
	"output_quality": 50
}
```

### Example Request

#### POST `v1/renders/740/make`

```
{
    "src": "https://picsum.photos/500/500",
}
```

#### Response

```
{
    "render": {
        "id": 740,
        "developer_notes": [
            "The `dark_available`, `default_output_format`, `default_output_quality`, `default_output_width`, `layers`, `method`, `plain_image`, `zone` properties are deprecated."
        ],
        "make": {
            "src": "https://s3.amazonaws.com/path-to-cdn-file.jpg",
            "meta": {
                "bytes": 14734,
                "mime": "image/jpeg",
                "microtime": 0.993969202041626,
                "is_dark": false,
                "width": 500,
                "height": 500
            }
        },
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

### Bad Requests
<table>
<thead>
<tr>
<th>Scenario</th>
<th>Response</th>
<th>Message</th>
</tr>
</thead>
<tbody>
<tr>
<td>Empty file</td>
<td>422</td>
<td>Please provide a valid image file that is not empty. <hr /><i>Recommendation: check your file</i></td>
</tr>
<tr>
<td>Cannot download</td>
<td>422</td>
<td>We are unable to download the image with the URL you provided (404) <hr /><i>Verify your CDN / host allows cross site requests (your CORS policy)</i></td>
</tr>
<tr>
<td>Required Prop Missing</td>
<td>422</td>
<td>Provide `attachment`, `src`, `random` or `artworks` in request. <hr /><i>Recommendation: check the json in the body of the request.</i></td>
</tr>
<tr>
<td>Server Failure</td>
<td>500</td>
<td>Sorry, a problem occurred. Please contact support.</td>
</tr>
<tr>
<td>Bad SVG (image embedded)</td>
<td>422</td>
<td>SVGs with images embedded are not permitted.</td>
</tr>
<tr>
<td>Bad SVG XML</td>
<td>422</td>
<td>We are unable to render your SVG. <hr /><i>Recommendation: verify your SVG is valid XML</i></td>
</tr>
<tr>
<td>SVG Service Down</td>
<td>500</td>
<td>We apologize, our SVG service cannot connect. <hr /><i>Recommendation: try again later / contact support</i></td>
</tr>
</tbody>
</table>
