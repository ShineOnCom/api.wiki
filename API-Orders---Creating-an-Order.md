### POST /v1/orders

**POST /v1/orders** - Creates an order

* [**Validation Errors**](#validation-errors)
* [**Examples**](#examples)

###Validation Errors

Possible Validation errors when creating an order:

- Return a 406 if the Shipment Notification URL is missing
- Return a 406 if the Print SKU is missing
- Return a 422 Unprocessable entity if the body structure is invalid. There should be an "order" wrapper with nested props like "line_items", "shipping_address", "shipment_notification_url",...
- Return a 404 if the Print SKU is not found.
- Return a 406 if the Print URL is missing and the sku requires one
- Return a 422 Unprocessable entity if either Print SKU or Print URL are missing altogether.
- Return a 406 if the address is malformed.

###Examples

Minimal Order Request body:
```
{
  "order": {
      "source_id": "fhwdgads",
      "email": "bob.norman@hostmail.com",
      "shipment_notification_url": "http://url.com/notification",
      "line_items": [
        {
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
        "id": 20020,
        "status": "on_hold",
        "customer_id": null,
        "source_id": "fhwdgads",
        "source_url": null,
        "source_name": null,
        "source_po_number": null,
        "packing_slip_url": null,
        "shipment_notification_url": null,
        "email": "bob.norman@hostmail.com",
        "note": null,
        "test": true,
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30020",
        "phone": null,
        "created_at": "2019-01-22T18:22:27+00:00",
        "updated_at": "2019-01-22T18:22:27+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": "000021548176938",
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
            },
            {
                "id": "000021548177484",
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
            },
            {
                "id": "000021548181347",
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