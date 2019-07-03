### POST `v1/renders/{render_id}/make`

Here are some examples of how you may structure the body of your POST request.

#### POST with `src` prop the specifies attribute

```
{
    "src": "https://lorempixel.com/500/500",
}
```

#### POST with `attachment` prop the specifies attribute base64 encode image data.

This option is not recommended for larger images, it'll slow down your requests substantially.

```
{
    "attachment": "/9j/4AAQSkZJRgABAQEAYABgAAD/...",
}
```

#### POST with `random` prop chooses are random image from lorempixel.com

This option is dependent on lorempixel being up and running and is purely for testing purposes.

```
{
	"random": 1
}
```

#### POST with optional properties to override default behavior

```
{
	"src": "https://lorempixel.com/500/500",
	"output_width": 500,
	"output_format": "jpg",
	"output_quality": 50
}
```

### Example Request

#### POST `v1/renders/740/make`

```
{
    "src": "https://lorempixel.com/500/500",
}
```

#### Response

```
{
    "render": {
        "id": 740,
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
            "optimized_height": 960,
            "optimized_width": 960,
            "upload_min_height": 2000,
            "upload_min_width": 2000
        },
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
<th>Context</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>