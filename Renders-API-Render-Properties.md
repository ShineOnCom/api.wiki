<table>
    <tbody>
    <tr>
        <td>id</td>
        <td>
<pre>
"id": 740,
</pre>
            <p>The id of the render.</p>
        </td>
    </tr>
    <tr>
        <td>developer_notes</td>
        <td>
<pre>
"developer_notes": [
    "The `dark_available`,
     `default_output_format`,
     `default_output_quality`,
     `default_output_width`,
     `layers`, `method`,
     `plain_image`, `zone`
     properties are deprecated."
]
</pre>
            <p>Properties still returned that should not be relied on.</p>
        </td>
    </tr>
    <tr>
        <td>make</td>
        <td>
<h4>On GET</h4>
<pre>
"make": null
</pre>
<h4>On POST to the `v1/renders/{render_id}/make` endpoint</h4>
<pre>
"make": {
    "src": "https://s3.amazonaws.com/path-to-cdn-file.jpg",
    "meta": {
        "bytes": 14348,
        "mime": "image/jpeg",
        "microtime": 3.1010959148406982,
        "is_dark": false,
        "width": 500,
        "height": 500
    }
}
</pre>
            <p>The make with this render (if artwork provided to make endpoint)</p>
        </td>
    </tr>
    <tr>
        <td>artwork</td>
        <td>
<pre>
"artwork": {
    "mask_src_url": "https://s3.amazonaws.com/path-to-file.png",
    "height": 960,
    "width": 960,
    "upload_min_height": 2000,
    "upload_min_width": 2000,
    "scope": "seller"
}
</pre>
            <p>The artwork configuration for this render.</p>
            <p>`height` and `width` are the dimensions the design should be supplied at.</p>
            <p>`scope` is `seller` or `buyer`, depending on who supplies the design.</p>
        </td>
    </tr>
    <tr>
        <td>artwork_areas</td>
        <td>
<pre>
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
</pre>
            <p>The areas this render draws, for a product with more than one design.</p>
            <p>Use each `key` in the `artworks` object on the make endpoint.</p>
            <p>Empty on a product with a single design. An area that is generated rather than supplied, such as a die cut outline, is never listed.</p>
        </td>
    </tr>
    <tr>
        <td>dark_available</td>
        <td>
<pre>
"dark_available": false
</pre>
            <p>If a dark version is available. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>default</td>
        <td>
<pre>
"default": true
</pre>
            <p>Is the render suitable to be displayed as the default</p>
        </td>
    </tr>
    <tr>
        <td>default_output_format</td>
        <td>
<pre>
"default_output_format": "png"
</pre>
            <p>The default output format. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>default_output_quality</td>
        <td>
<pre>
"default_output_quality": 85
</pre>
            <p>The default output quality. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>default_output_width</td>
        <td>
<pre>
"default_output_width": 1000
</pre>
            <p>The default output width. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>default_position</td>
        <td>
<pre>
"default_position": 1000
</pre>
            <p>The suggested default position amongst other renders</p>
        </td>
    </tr>
    <tr>
        <td>width</td>
        <td>
<pre>
"width": 1000  
</pre>
            <p>The width of the files that compose this render</p>
        </td>
    </tr>
    <tr>
        <td>height</td>
        <td>
<pre>
"height": 1000
</pre>
            <p>The height of the files that compose this render</p>
        </td>
    </tr>
    <tr>
        <td>method</td>
        <td>
<pre>
"method": "simple"
</pre>
            <p>The method of how this render is composed.</p>
            <p>e.g. `simple`, `perspective`, or `plain_image`. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>zone</td>
        <td>
<pre>
"zone": {
    "width": 556,
    "height": 556,
    "offset_x": "215.0000",
    "offset_y": "344.0000"
}
</pre>
            <p>The zone in which an artwork will be placed with a make. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>layers</td>
        <td>
<pre>
"layers": {
    "bottom_src": "https://s3.amazonaws.com/path-to-file.png",
    "top_src": "https://s3.amazonaws.com/path-to-file.png",
    "top_dark_src": null
}
</pre>
            <p>The layers that compose the render with a make, less the artwork file itself.</p>
            <p>Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>label</td>
        <td>
<pre>
"label": "silver-straight-forward"
</pre>
            <p>A convenience label for the render, a slug.</p>
        </td>
    </tr>
    <tr>
        <td>plain_image</td>
        <td>
<pre>
"plain_image": false
</pre>
            <p>A boolean with explicit states whether is a plain image or not. Deprecated.</p>
        </td>
    </tr>
    <tr>
        <td>published_at</td>
        <td>
<pre>
"published_at": "2019-05-07T18:29:28+00:00"
</pre>
            <p>When the render was published</p>
        </td>
    </tr>
    <tr>
        <td>created_at</td>
        <td>
<pre>
"created_at": "2019-05-07T18:25:21+00:00"
</pre>
            <p>When the render was original created</p>
        </td>
    </tr>
    <tr>
        <td>updated_at</td>
        <td>
<pre>
"updated_at": "2019-05-07T18:30:42+00:00"
</pre>
            <p>When the render was last updated</p>
        </td>
    </tr>
</table>
