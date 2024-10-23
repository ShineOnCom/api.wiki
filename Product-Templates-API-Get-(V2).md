### GET `v2/product_templates`

### Example

#### GET `v2/product_templates`

##### Params

<table>
    <tbody>
        <tr>
            <td>page</td>
            <td>Pagination page number</td>
        </tr>
        <tr>
            <td>per_page</td>
            <td>Product templates per page</td>
        </tr>
        <tr>
            <td>published</td>
            <td>Filter product templates. (1 or 0)</td>
        </tr>
        <tr>
            <td>buyer_upload</td>
            <td>Filter product templates. (1 or 0)</td>
        </tr>
        <tr>
            <td>search</td>
            <td>Filter product templates by number. (eg PT-1)</td>
        </tr>
    </tbody>
</table>

##### Notes about personalizations
The `personalizations` array in the response lists the acceptable personalizations for the given Product template. A personalization object is a piece of data point that is required for producing products created from the product template. They could be `text`, `images`, `select options` and so on. The table below explains each key.

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>key</td>
            <td>A unique identifier of the personalization. This would be required when sending the value of the personalization on the orders endpoint</td>
        </tr>
        <tr>
            <td>name</td>
            <td>Name of the personalization.</td>
        </tr>
        <tr>
            <td>type</td>
            <td>Type of data allowed for the personalization. Options are `text`, `image_url`, `svg_url` and `choice`</td>
        </tr>
        <tr>
            <td>required</td>
            <td>If this personalization is required</td>
        </tr>
        <tr>
            <td>validations</td>
            <td>An object that shows the rules that would be applied to the personalization. Make sure the value provided already pass this validation rules to avoid an error on the orders endpoint</td>
        </tr>
    </tbody>
</table>

### Response:
```
{
    "product_templates": [
        {
            "id": 2,
            "product_template": "PT-2",
            "parent_id": 1,
            "siblings": [
                3,
                4,
                5
            ],
            "engraving_sibling_id": 3,
            "buyer_uploads": false,
            "base_cost": 11.3,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
            "title": "Military Chain (Silver)",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "stainless",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 1,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T07:40:12+00:00",
                    "dark_available": false,
                    "default": false,
                    "default_output_format": "png",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1035,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 586,
                            "y": 287
                        },
                        {
                            "x": 804,
                            "y": 505
                        },
                        {
                            "x": 385,
                            "y": 905
                        },
                        {
                            "x": 162,
                            "y": 686
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/1/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/1/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "dog-tag-2874",
                    "published_at": "2018-03-23T18:52:39+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T07:40:25+00:00"
                }
            ],
            "published_at": "2018-04-05T19:29:25+00:00",
            "personalizations": [
                {
                    "key": "front",
                    "name": "Front Artwork",
                    "type": "image_url",
                    "required": 1,
                    "description": "Front artwork description",
                    "sample_image_src": "https://s3.amazonaws.com/front-artwork.png",
                    "validations": {
                        "width": 500,
                        "height": 500,
                        "max_size": 500,
                        "file_types": "png,jpg",
                        "strict_dimensions": 1
                    }
                }
            ]
        }
    ],
    "links": {
        "first": "https://local.api.shineon.com/v1/product_templates?page=1",
        "last": "https://local.api.shineon.com/v1/product_templates?page=2",
        "prev": null,
        "next": "https://local.api.shineon.com/v1/product_templates?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 2,
        "links": [
            {
                "url": null,
                "label": "&laquo; Previous",
                "active": false
            },
            {
                "url": "https://local.api.shineon.com/v1/product_templates?page=1",
                "label": "1",
                "active": true
            },
            {
                "url": "https://local.api.shineon.com/v1/product_templates?page=2",
                "label": "2",
                "active": false
            },
            {
                "url": "https://local.api.shineon.com/v1/product_templates?page=2",
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "path": "https://local.api.shineon.com/v1/product_templates",
        "per_page": 15,
        "to": 15,
        "total": 29
    }
}
```