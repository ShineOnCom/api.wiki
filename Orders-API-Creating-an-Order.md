### POST /v1/orders

**POST /v1/orders** - Creates an order

* [**Request Body**](#request-body)
* [**Validation Errors**](#validation-errors)
* [**Examples**](#examples)
    * [**Minimal request**](#minimal-order-request-body)

### Request body

The request body must have an `order` wrapper.

The Order must have:
- a `store_order_id` or `source_id` - a order ID, unique for this store.
- a `line_items` array
- a `shipping_address` array
- a `shipment_notification_url`

Each line item must have:
- a `store_line_item_id` - a line item ID, unique for this store
- a `sku` - valid ShineOn SKU that belongs to the auth user. example: "SO-20021"
- a `quantity`

The Shipping Address must have:
- a `name` 
- an `address1`
- a `city`
- a `zip`
- a `country_code`


### Validation Errors

Possible Validation errors when creating an order:

- Return a 422 if the body structure is invalid. There should be an "order" wrapper with nested props like "line_items", "shipping_address",...
- Return a 422 if there's no `store_order_id` or `source_id` properties no the order
- Return a 422 if there's no `store_line_item_id` on each line_item
- Return a 422 if there's no `quantity` on each line_item
- Return a 406 if the order already exists for this user
- Return a 406 if the `shipment_notification_url` is missing or invalid
- Return a 406 if the Print SKU is missing
- Return a 404 if the Print SKU is not found.
- Return a 406 if the Print URL is missing and the sku requires one
- Return a 422 Unprocessable entity if either Print SKU or Print URL are missing altogether.
- Return a 406 if the address is malformed.

### Examples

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