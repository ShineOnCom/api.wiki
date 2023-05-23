### GET Sku

Retrieves a single sku

**GET /v1/skus/{sku_id}**

### Response: 

```
{  
  "sku": {
    "sku": "SO-20023",
    "title": "Snake Chain (Silver) / With Personalized Engraving Text",
    "product_title": "Heart",
    "variant_title": "Snake Chain (Silver)",
    "product_id": 20014,
    "base_cost": "9.97",
    "artwork": {
      "mask_src_url": "https://s3.amazonaws.com/path-to-file.png",
      "optimized_height": 960,
      "optimized_width": 960,
      "upload_min_height": "2000",
      "upload_min_width": "2000"
    },
    "properties": {
      "buyer_uploads": 0,
      "engravings": "2",
      "metal": "stainless",
      "type": "necklace",
      "shape": "heart",
      "size_option": "0"
    },
    "created_at": "2019-01-28T17:15:40+00:00",
    "updated_at": "2019-01-28T17:15:40+00:00",
    "renders": [
      740,
      ... and more renders
    ]
  }
}
```

> To get the full render details for a given render id from the response above, please call the [renders](https://github.com/ShineOnCom/api/wiki/Render-API-Get-Render) endpoint.