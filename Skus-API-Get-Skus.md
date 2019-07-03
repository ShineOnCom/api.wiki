### GET /v1/Skus

Retrieves a list of your skus.

**GET /v1/skus**

Response:
```
{
  "skus": [
    {
      "sku": "SO-20023",
      "title": "Luxury Bangle (Silver)",
      "product_id": 20014,
      "base_cost": "9.97",
      "artwork": {
        "mask_src_url": "https://s3.eu-west-3.amazonaws.com/shineon-cdn-public/fulfillment/product_templates/1/prepress_src/4.png",
        "optimized_height": 960,
        "optimized_width": 960,
        "upload_min_height": "2000",
        "upload_min_width": "2000"
      },
      "properties": {
        "buyer_uploads": 0,
        "engravings": "0",
        "metal": "stainless",
        "type": "bangle",
        "shape": "circle",
        "size_option": "0"
      },
      "created_at": "2019-01-28T17:15:40+00:00",
      "updated_at": "2019-01-28T17:15:40+00:00",
      "renders": [
        {
            "id": 740,
            "make": null,
            "artwork": {
                "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-dan-public/fulfillment/product_templates/136/prepress_src/1.png",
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
                "bottom_src": "https://s3.amazonaws.com/shineon-cdn-dan-public/fulfillment/transformations/740/background_src/2.png",
                "top_src": "https://s3.amazonaws.com/shineon-cdn-dan-public/fulfillment/transformations/740/img_src/2.png",
                "top_dark_src": null
            },
            "label": "snake-silver-straight-forward-buyer-upload-config-image",
            "published_at": "2019-05-07T18:29:28+00:00",
            "plain_image": false,
            "updated_at": "2019-05-07T18:30:42+00:00"
        },
        {
          "...": "and more renders"
        }
      ]
    },
    {
      "...": "and more skus"
    }
  ]
}
```