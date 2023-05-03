### GET `v1/product_templates`

### Example

#### GET `v1/product_templates`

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
            "published_at": "2018-04-05T19:29:25+00:00"
        },
        {
            "id": 3,
            "product_template": "PT-3",
            "parent_id": 1,
            "siblings": [
                2,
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
                "engravings": "2",
                "metal": "stainless",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 2,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T07:40:47+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "png",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1014,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 69,
                            "y": 304
                        },
                        {
                            "x": 368,
                            "y": 306
                        },
                        {
                            "x": 365,
                            "y": 837
                        },
                        {
                            "x": 70,
                            "y": 842
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/2/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/2/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "dog-tag-engraved new",
                    "published_at": "2018-04-05T19:25:52+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T07:41:06+00:00"
                }
            ],
            "published_at": "2018-04-05T19:29:25+00:00"
        },
        {
            "id": 4,
            "product_template": "PT-4",
            "parent_id": 1,
            "siblings": [
                2,
                3,
                5
            ],
            "engraving_sibling_id": 5,
            "buyer_uploads": false,
            "base_cost": 16.8,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
            "title": "Military Chain (Gold)",
            "position": 2,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "gold",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 3,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T07:41:28+00:00",
                    "dark_available": true,
                    "default": false,
                    "default_output_format": "png",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1131,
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
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/3/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/3/img_src/2.png",
                        "top_dark_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/3/img_dark_src/1.png"
                    },
                    "label": "dog-tag-gold-2874",
                    "published_at": "2018-04-05T20:39:00+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T07:41:57+00:00"
                }
            ],
            "published_at": "2018-04-05T20:39:47+00:00"
        },
        {
            "id": 5,
            "product_template": "PT-5",
            "parent_id": 1,
            "siblings": [
                2,
                3,
                4
            ],
            "engraving_sibling_id": 5,
            "buyer_uploads": false,
            "base_cost": 16.8,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
            "title": "Military Chain (Gold)",
            "position": 2,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "2",
                "metal": "gold",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 4,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/1/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T07:42:20+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "png",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1114,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 64,
                            "y": 305
                        },
                        {
                            "x": 364,
                            "y": 313
                        },
                        {
                            "x": 365,
                            "y": 842
                        },
                        {
                            "x": 64,
                            "y": 839
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/4/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/4/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "dog-tag-engraved new",
                    "published_at": "2018-04-05T20:39:33+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T07:42:34+00:00"
                }
            ],
            "published_at": "2018-04-05T20:39:47+00:00"
        },
        {
            "id": 7,
            "product_template": "PT-7",
            "parent_id": 6,
            "siblings": [
                8,
                9,
                10,
                47
            ],
            "engraving_sibling_id": 8,
            "buyer_uploads": true,
            "base_cost": 11.3,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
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
                    "id": 5,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T13:56:53+00:00",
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
                        "width": 286,
                        "height": 286,
                        "offset_x": "377.0000",
                        "offset_y": "367.0000"
                    },
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/5/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/5/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "dog-tag-2900",
                    "published_at": "2018-04-24T17:50:57+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T13:57:07+00:00"
                }
            ],
            "published_at": "2018-04-24T17:51:49+00:00"
        },
        {
            "id": 8,
            "product_template": "PT-8",
            "parent_id": 6,
            "siblings": [
                7,
                9,
                10,
                47
            ],
            "engraving_sibling_id": 8,
            "buyer_uploads": true,
            "base_cost": 11.3,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
            "title": "Military Chain (Silver)",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "2",
                "metal": "stainless",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 6,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T13:57:42+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1011,
                    "width": 1000,
                    "height": 1000,
                    "method": "simple",
                    "zone": {
                        "width": 306,
                        "height": 306,
                        "offset_x": "626.0000",
                        "offset_y": "386.0000"
                    },
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/6/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/6/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "catalog-army-dogtag-silver-necklace",
                    "published_at": "2020-04-27T18:57:58+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T13:57:55+00:00"
                }
            ],
            "published_at": "2018-04-24T17:51:49+00:00"
        },
        {
            "id": 9,
            "product_template": "PT-9",
            "parent_id": 6,
            "siblings": [
                7,
                8,
                10,
                47
            ],
            "engraving_sibling_id": 10,
            "buyer_uploads": true,
            "base_cost": 16.8,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
            "title": "Military Chain (Gold)",
            "position": 2,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "gold",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 7,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T13:58:30+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "png",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1100,
                    "width": 1000,
                    "height": 1000,
                    "method": "simple",
                    "zone": {
                        "width": 282,
                        "height": 282,
                        "offset_x": "366.0000",
                        "offset_y": "367.0000"
                    },
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/7/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/7/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "dog-tag-gold-2900",
                    "published_at": "2018-04-24T18:10:24+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T13:58:43+00:00"
                }
            ],
            "published_at": "2018-04-24T18:12:43+00:00"
        },
        {
            "id": 10,
            "product_template": "PT-10",
            "parent_id": 6,
            "siblings": [
                7,
                8,
                9,
                47
            ],
            "engraving_sibling_id": 10,
            "buyer_uploads": true,
            "base_cost": 16.8,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
            "title": "Military Chain (Gold)",
            "position": 2,
            "optimized_height": 1000,
            "optimized_width": 548,
            "upload_min_height": "2754",
            "upload_min_width": "2754",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "2",
                "metal": "gold",
                "type": "dog-chain",
                "shape": "dogtag",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 8,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/6/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 548,
                        "upload_min_height": 2754,
                        "upload_min_width": 1500
                    },
                    "created_at": "2022-12-14T13:59:08+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1111,
                    "width": 1000,
                    "height": 1000,
                    "method": "simple",
                    "zone": {
                        "width": 306,
                        "height": 306,
                        "offset_x": "626.0000",
                        "offset_y": "386.0000"
                    },
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/8/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/8/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "catalog-army-dogtag-gold-necklace",
                    "published_at": "2018-04-24T18:20:54+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-14T13:59:22+00:00"
                }
            ],
            "published_at": "2018-04-24T18:12:43+00:00"
        },
        {
            "id": 12,
            "product_template": "PT-12",
            "parent_id": 11,
            "siblings": [
                13,
                14,
                15
            ],
            "engraving_sibling_id": 14,
            "buyer_uploads": false,
            "base_cost": 19.9,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
            "title": "18K Yellow Gold Finish",
            "position": 103,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "gold",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 9,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-15T13:12:49+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1100,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 29,
                            "y": 46
                        },
                        {
                            "x": 964,
                            "y": 40
                        },
                        {
                            "x": 974,
                            "y": 968
                        },
                        {
                            "x": 34,
                            "y": 975
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/9/background_src/1.jpg",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/9/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Interlocking Heart Gold 1",
                    "published_at": "2022-06-20T12:17:40+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-15T13:13:01+00:00"
                }
            ],
            "published_at": "2022-06-20T13:44:41+00:00"
        },
        {
            "id": 13,
            "product_template": "PT-13",
            "parent_id": 11,
            "siblings": [
                12,
                14,
                15
            ],
            "engraving_sibling_id": 15,
            "buyer_uploads": false,
            "base_cost": 14.4,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
            "title": "Polished Stainless Steel & Rose Gold Finish",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "stainless",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 10,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-15T13:13:21+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1000,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 13,
                            "y": 25
                        },
                        {
                            "x": 967,
                            "y": 20
                        },
                        {
                            "x": 972,
                            "y": 979
                        },
                        {
                            "x": 25,
                            "y": 977
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/10/background_src/1.jpg",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/10/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Interlocking Heart AMZ",
                    "published_at": "2022-06-16T17:55:42+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-15T13:13:46+00:00"
                }
            ],
            "published_at": "2022-06-20T13:44:41+00:00"
        },
        {
            "id": 14,
            "product_template": "PT-14",
            "parent_id": 11,
            "siblings": [
                12,
                13,
                15
            ],
            "engraving_sibling_id": 12,
            "buyer_uploads": false,
            "base_cost": 32.4,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
            "title": "18K Yellow Gold Finish",
            "position": 103,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "gold",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 11,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-15T13:14:10+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 2100,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 200,
                            "y": 297
                        },
                        {
                            "x": 824,
                            "y": 293
                        },
                        {
                            "x": 828,
                            "y": 916
                        },
                        {
                            "x": 207,
                            "y": 917
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/11/background_src/1.jpg",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/11/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Interlocking Heart Gold Lux 1",
                    "published_at": "2022-06-20T12:18:16+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-15T13:14:24+00:00"
                }
            ],
            "published_at": "2022-06-20T13:44:41+00:00"
        },
        {
            "id": 15,
            "product_template": "PT-15",
            "parent_id": 11,
            "siblings": [
                12,
                13,
                14
            ],
            "engraving_sibling_id": 13,
            "buyer_uploads": false,
            "base_cost": 26.9,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
            "title": "Polished Stainless Steel & Rose Gold Finish",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "stainless",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 12,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/11/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-15T13:14:41+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 2000,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 203,
                            "y": 306
                        },
                        {
                            "x": 815,
                            "y": 299
                        },
                        {
                            "x": 817,
                            "y": 908
                        },
                        {
                            "x": 215,
                            "y": 910
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/12/background_src/1.jpg",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/12/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Interlocking Heart Lux AMZ",
                    "published_at": "2022-06-16T17:56:39+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-15T13:14:58+00:00"
                }
            ],
            "published_at": "2022-06-20T13:44:41+00:00"
        },
        {
            "id": 22,
            "product_template": "PT-22",
            "parent_id": 21,
            "siblings": [
                23
            ],
            "engraving_sibling_id": null,
            "buyer_uploads": false,
            "base_cost": 23.85,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/21/prepress_src/1.png",
            "title": "Two Tone Box",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "1",
                "metal": "stainless",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 17,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/21/prepress_src/1.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-16T15:32:13+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1022,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 434,
                            "y": 157
                        },
                        {
                            "x": 850,
                            "y": 378
                        },
                        {
                            "x": 617,
                            "y": 772
                        },
                        {
                            "x": 184,
                            "y": 560
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/17/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/17/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Watch SVG 1",
                    "published_at": "2021-05-20T14:53:44+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-16T15:32:29+00:00"
                }
            ],
            "published_at": "2021-07-29T15:51:22+00:00"
        },
        {
            "id": 23,
            "product_template": "PT-23",
            "parent_id": 21,
            "siblings": [
                22
            ],
            "engraving_sibling_id": null,
            "buyer_uploads": false,
            "base_cost": 37.35,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/21/prepress_src/1.png",
            "title": "Luxury Box w/LED",
            "position": 2,
            "optimized_height": 1000,
            "optimized_width": 1000,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "1",
                "metal": "stainless",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 18,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/21/prepress_src/1.png",
                        "optimized_height": 1000,
                        "optimized_width": 1000,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-16T15:32:42+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1100,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 548,
                            "y": 377
                        },
                        {
                            "x": 780,
                            "y": 290
                        },
                        {
                            "x": 905,
                            "y": 492
                        },
                        {
                            "x": 654,
                            "y": 597
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/18/background_src/2.png",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/18/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Watch w Wood Box 1",
                    "published_at": "2021-08-18T18:24:57+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-16T15:32:58+00:00"
                }
            ],
            "published_at": "2021-08-07T15:41:57+00:00"
        },
        {
            "id": 25,
            "product_template": "PT-25",
            "parent_id": 24,
            "siblings": [],
            "engraving_sibling_id": null,
            "buyer_uploads": false,
            "base_cost": 53,
            "artwork_mask_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/24/prepress_src/2.png",
            "title": "Luxury Box w/LED",
            "position": 1,
            "optimized_height": 1000,
            "optimized_width": 928,
            "upload_min_height": "1000",
            "upload_min_width": "1000",
            "metafields": {
                "atc_upsell": "none",
                "engravings": "0",
                "metal": "other",
                "type": "other",
                "shape": "other",
                "size_option": "0"
            },
            "transformations": [
                {
                    "id": 19,
                    "make": null,
                    "artwork": {
                        "mask_src_url": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/product_templates/24/prepress_src/2.png",
                        "optimized_height": 1000,
                        "optimized_width": 928,
                        "upload_min_height": 1000,
                        "upload_min_width": 1000
                    },
                    "created_at": "2022-12-20T08:18:26+00:00",
                    "dark_available": false,
                    "default": true,
                    "default_output_format": "jpg",
                    "default_output_quality": 85,
                    "default_output_width": 1000,
                    "default_position": 1005,
                    "width": 1000,
                    "height": 1000,
                    "method": "perspective",
                    "zone": [
                        {
                            "x": 439,
                            "y": 192
                        },
                        {
                            "x": 757,
                            "y": 169
                        },
                        {
                            "x": 747,
                            "y": 504
                        },
                        {
                            "x": 439,
                            "y": 528
                        }
                    ],
                    "layers": {
                        "bottom_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/19/background_src/1.jpg",
                        "top_src": "https://s3.amazonaws.com/shineon-cdn-victor-public/fulfillment/transformations/19/img_src/2.png",
                        "top_dark_src": null
                    },
                    "label": "Skeleton Watch 1",
                    "published_at": "2022-04-27T17:33:41+00:00",
                    "plain_image": false,
                    "updated_at": "2022-12-20T08:18:39+00:00"
                }
            ],
            "published_at": "2022-04-29T18:00:22+00:00"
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