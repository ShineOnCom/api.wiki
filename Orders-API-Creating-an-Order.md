### POST /v1/orders

Creates an order

* [**Request Body**](#request-body)
* [**Validation Errors**](#validation-errors)
* [**Examples**](#examples)
    * [**Minimal request**](#minimal-order-request-body)
    * [**Complete request**](#complete-order-request-body)
    
### Request body

The request body must have an `order` wrapper.

The `order` must have:
- a `store_order_id` or `source_id` - a order ID, unique for this store.
- a `line_items` array
- a `shipping_address` array
- a `shipment_notification_url`

Each `line_item` must have:
- a `store_line_item_id` - a line item ID, unique for this store
- a `sku` - valid ShineOn SKU that belongs to the auth user. example: "SO-20021"
- a `quantity`

The `shipping_address` must have:
- a `name` 
- an `address1`
- a `city`
- a `zip`
- a `country_code`


### Validation Errors

Possible Validation errors when creating an order:

- Return a 422 if the body structure is invalid. There should be an "order" wrapper with nested props like "line_items", "shipping_address",...
- Return a 422 if there's no `store_order_id` or `source_id` properties no the order.
- Return a 422 if there's no `store_line_item_id` on each line_item.
- Return a 422 if there's no `quantity` on each line_item.
- Return a 406 if the order already exists for this user.
- Return a 406 if the `shipment_notification_url` is missing or invalid.
- Return a 406 if the Print SKU is missing.
- Return a 404 if the Print SKU is not found.
- Return a 406 if the Print URL is missing and the sku requires one
- Return a 422 Unprocessable entity if either Print SKU or Print URL are missing altogether.
- Return a 406 if the address is malformed.
- Return a 500 if an unhandle exception was thrown.

### Examples

* [**Minimal request**](#minimal-order-request-body)
* [**Complete request**](#complete-order-request-body)
    
#### Minimal Order Request body:

Request body:
```
{
  "order": {
      "source_id": 1548675201,
      "email": "bob.norman@hostmail.com",
      "shipment_notification_url": "http://url.com/notification",
      "line_items": [
        {
          "store_line_item_id": 111222333,	
          "sku": "SO-20021",
          "quantity": 1
        }
      ],
      "shipping_address": {
        "name": "Bob Norman",
        "address1": "Chestnut Street 92",
        "city": "Louisville",
        "zip": "40202",
        "country_code": "US"
      }
    }
}
```

Response:
```
{
  "order": {
    "id": 20028,
    "status": "on_hold",
    "customer_id": null,
    "source_id": "1548675005",
    "source_url": null,
    "source_name": null,
    "source_po_number": null,
    "packing_slip_url": null,
    "shipment_notification_url": null,
    "email": "bob.norman.1548675005@hostmail.com",
    "note": null,
    "test": true,
    "total_price": "39.95",
    "subtotal_price": "39.95",
    "total_weight": 28,
    "total_tax": "0.00",
    "name": "SHINE-30028",
    "phone": null,
    "created_at": "2019-01-28T11:30:05+00:00",
    "updated_at": "2019-01-28T11:30:05+00:00",
    "cancelled_at": null,
    "cancel_reason": null,
    "line_items": [
      {
        "id": 20029,
        "store_line_item_id": "1548675005",
        "variant_id": "000021548171607",
        "title": "Biker Heart Pendant Necklace",
        "quantity": 1,
        "price": "39.95",
        "sku": "SO-20021",
        "variant_title": "Stainless Pendant & Necklace",
        "product_id": "000021548171607",
        "name": "Biker Heart Pendant Necklace",
        "properties": [],
        "grams": 28,
        "fulfillment_id": null
      }
    ],
    "billing_address": {
      "first_name": "Bob",
      "address1": "Chestnut Street 92",
      "phone": null,
      "city": "Louisville",
      "zip": "40202",
      "province": null,
      "country": null,
      "last_name": "Norman",
      "address2": null,
      "company": null,
      "name": "Bob Norman",
      "country_code": "US",
      "province_code": null
    },
    "shipping_address": {
      "first_name": "Bob",
      "address1": "Chestnut Street 92",
      "phone": null,
      "city": "Louisville",
      "zip": "40202",
      "province": null,
      "country": null,
      "last_name": "Norman",
      "address2": null,
      "company": null,
      "name": "Bob Norman",
      "country_code": "US",
      "province_code": null
    },
    "fulfillments": []
  }
}
```


#### Complete Order Request body:

Request body:
```
{
  "order": {
    "source_id": 1548689011,
    "shipment_notification_url": "http://someurl.com/notification",
    "source_name": "YHMC-5044-01",
    "source_url": "http://sourceurl.com",
    "packing_slip_url": "http://packingslipurl.com",
    "source_po_number": "999555",
    "email": "bob.norman@hostmail.com",
    "number": 4044,
    "note": "note on order",
    "total_price": "70.90",
    "subtotal_price": "64.95",
    "total_weight": 453,
    "total_tax": "0.00",
    "taxes_included": true,
    "currency": "USD",
    "financial_status": "paid",
    "confirmed": true,
    "total_discounts": "0.00",
    "total_line_items_price": "64.95",
    "referring_site": "http://m.facebook.com",
    "landing_site": "/products/personalized-heart-pendant",
    "cancelled_at": null,
    "cancel_reason": null,
    "total_price_usd": "70.90",
    "checkout_id": 2436296507434,
    "checkout_token": "975a3012a4c8aee1c4aaef4dcf0f008c",
    "reference": null,
    "processed_at": "2019-01-13T17:33:50-05:00",
    "device_id": null,
    "phone": "+12767919935",
    "customer_locale": "en",
    "landing_site_ref": null,
    "discount_applications": [],
    "discount_codes": [],
    "note_attributes": [],
    "fulfillment_status": null,
    "tax_lines": [],
    "tags": "",
    "total_tip_received": "0.0",
    "line_items": [
      {
        "store_line_item_id": 1548689011,
        "sku": "SO-20021",
        "quantity": 1,
        "title": "Personalized Heart Pendant",
        "price": "64.95",
        "name": "Personalized Heart Pendant - Luxury Necklace (Gold) / Yes",
        "properties": [
          {
            "name": "Upload",
            "value": "http://lorempixel.com/100/100/"
          },
          {
            "name": "_UploadData",
            "value": "x:69,y:0,w:513,h:519,r:0,ar:0.9875"
          },
          {
            "name": "Engraving Line 1",
            "value": "Love you always"
          },
          {
            "name": "Engraving Line 2",
            "value": "Bob"
          }
        ],
        "grams": 454,
        "total_discount": "0.00",
        "fulfillment_status": null,
        "discount_allocations": [],
        "tax_lines": []
      }
    ],
    "billing_address": {
      "first_name": "Bob",
      "address1": "Chestnut Street 92",
      "phone": "2767919935",
      "city": "Louisville",
      "zip": "40202",
      "province": "Virginia",
      "country": "United States",
      "last_name": "Norman",
      "address2": "",
      "company": null,
      "latitude": 36.6173336,
      "longitude": -82.1946614,
      "name": "Bob Norman",
      "country_code": "US",
      "province_code": "VA"
    },
    "shipping_address": {
      "first_name": "Bob",
      "address1": "Chestnut Street 92",
      "phone": "2767919935",
      "city": "Louisville",
      "zip": "40202",
      "province": "Virginia",
      "country": "United States",
      "last_name": "Norman",
      "address2": "",
      "company": null,
      "latitude": 36.6173336,
      "longitude": -82.1946614,
      "name": "Bob Norman",
      "country_code": "US",
      "province_code": "VA"
    },
    "fulfillments": [],
    "client_details": {
      "browser_ip": "174.194.33.217",
      "accept_language": "en-us",
      "user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 12_1_2 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/16C101 [FBAN/FBIOS;FBAV/202.0.0.55.99;FBBV/135472877;FBDV/iPhone11,8;FBMD/iPhone;FBSN/iOS;FBSV/12.1.2;FBSS/2;FBCR/Verizon;FBID/phone;FBLC/en_US;FBOP/5;FBRV/135725991]",
      "session_hash": null,
      "browser_width": 375,
      "browser_height": 675
    },
    "refunds": [],
    "payment_details": {
      "credit_card_bin": "400022",
      "avs_result_code": "N",
      "cvv_result_code": "M",
      "credit_card_number": "•••• •••• •••• 0985",
      "credit_card_company": "Visa"
    },
    "customer": {
      "id": 1073423777834,
      "email": "bob.norman@hostmail.com",
      "accepts_marketing": true,
      "first_name": "Bob",
      "last_name": "Norman",
      "orders_count": 1,
      "state": "disabled",
      "total_spent": "70.90",
      "last_order_id": 790185672746,
      "note": null,
      "phone": "+12767919935",
      "tags": ""
    }
  }
}   
```

Response:
```
{
    "order": {
        "id": 20036,
        "status": "on_hold",
        "customer_id": 4294967295,
        "source_id": "1548688440",
        "source_url": "http://sourceurl.com",
        "source_name": "YHMC-5044-01",
        "source_po_number": 999555,
        "packing_slip_url": "http://packingslipurl.com",
        "shipment_notification_url": "http://someurl.com/notification",
        "email": "bob.norman@hostmail.com",
        "note": "note on order",
        "test": true,
        "currency": "USD",
        "total_price": "70.90",
        "subtotal_price": "64.95",
        "total_weight": 453,
        "total_tax": "0.00",
        "name": "SHINE-30036",
        "phone": "+12767919935",
        "created_at": "2019-01-28T15:14:00+00:00",
        "updated_at": "2019-01-28T15:14:00+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": 20036,
                "store_line_item_id": "1548688440",
                "variant_id": "000021548171607",
                "title": "Biker Heart Pendant Necklace",
                "quantity": 1,
                "price": "39.95",
                "sku": "SO-20021",
                "variant_title": "Stainless Pendant & Necklace",
                "product_id": "000021548171607",
                "name": "Biker Heart Pendant Necklace",
                "properties": [
                    {
                        "name": "Upload",
                        "value": "http://lorempixel.com/100/100/"
                    },
                    {
                        "name": "_UploadData",
                        "value": "x:69,y:0,w:513,h:519,r:0,ar:0.9875"
                    },
                    {
                        "name": "Engraving Line 1",
                        "value": "Love you always"
                    },
                    {
                        "name": "Engraving Line 2",
                        "value": "Bob"
                    }
                ],
                "grams": 28,
                "fulfillment_id": null
            }
        ],
        "billing_address": {
            "first_name": "Bob",
            "address1": "Chestnut Street 92",
            "phone": "2767919935",
            "city": "Louisville",
            "zip": "40202",
            "province": null,
            "country": "United States",
            "last_name": "Norman",
            "address2": null,
            "company": null,
            "name": "Bob Norman",
            "country_code": "US",
            "province_code": "VA"
        },
        "shipping_address": {
            "first_name": "Bob",
            "address1": "Chestnut Street 92",
            "phone": "2767919935",
            "city": "Louisville",
            "zip": "40202",
            "province": null,
            "country": "United States",
            "last_name": "Norman",
            "address2": null,
            "company": null,
            "name": "Bob Norman",
            "country_code": "US",
            "province_code": "VA"
        },
        "fulfillments": []
    }
}
```