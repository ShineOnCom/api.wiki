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
- if the sku has personalized engraving it will require a properties object with the keys: "Engraving Line 1", "Engraving Line 2"... You can send has many lines as the sku allows.
- if the sku requires artwork it will require a "print_url" property directly on the line_item or in the line_item properties object
- if the sku is a ring it will require a property  with the key "Size (US)" and an integer value.     

The `shipping_address` must have:
- a `name` 
- an `address1`
- a `city`
- a `zip`
- a `country_code`

Specifying the `shipping_method`:

The `shipping_method` can be set has a property on the order.

It's not required and it will default to the 'standard' shipping method applicable for that order.

For example, for an order to USA it will default to `standard-us`.

If there's no `shipping_method` specified for the country's order it will use the `international` shipping method.

The available shipping methods are:

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Countries</th>
            <th>Cost First Unit</th>
            <th>Cost Subsequent Unit</th>    
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>standard-us</td>
            <td>US</td>
            <td>$3.50</td>
            <td>$2.50</td>
        </tr>
        <tr>
            <td>standard-ca</td>
            <td>CA</td>
            <td>$7.00</td>
            <td>$6.00</td>            
        </tr>
        <tr>
            <td>standard-intl</td>
            <td>International (all but USA and CA)</td>
            <td>$10.50</td>
            <td>$9.50</td> 
        </tr>
    </tbody>
</table>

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
      "source_id": 1548951379,
      "email": "bob.norman@hostmail.com",
      "shipment_notification_url": "http://url.com/notification",
      "line_items": [
        {
          "store_line_item_id": 1548951379,	
          "sku": "SO-20033",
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
```json
{
    "order": {
        "id": 20075,
        "status": "on_hold",
        "store_customer_id": null,
        "store_order_id": "1548948755",
        "source_id": "1548948755",
        "source_url": null,
        "source_name": null,
        "source_po_number": null,
        "packing_slip_url": null,
        "shipment_notification_url": "http://url.com/notification",
        "shipping_method": "standard-us",
        "email": "bob.norman@hostmail.com",
        "note": null,
        "test": true,
        "currency": null,
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30075",
        "phone": null,
        "created_at": "2019-01-31T15:32:35+00:00",
        "updated_at": "2019-01-31T15:32:35+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": 20101,
                "store_line_item_id": "1548948755",
                "sku": "SO-20021",
                "title": "Stainless Pendant & Necklace",
                "quantity": 1,
                "price": "39.95",
                "grams": 28,
                "properties": []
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
```json
{
  "order": {
    "source_id": 1548951549,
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
        "store_line_item_id": 1548951549,
        "sku": "{{existing_sku_bu_engraved}}",
        "quantity": 1,
        "title": "Personalized Heart Pendant",
        "price": "64.95",
        "name": "Personalized Heart Pendant - Luxury Necklace (Gold) / Yes",
        "properties": {
        	"print_url": "http://lorempixel.com/100/100/",
                "Engraving Line 1": "Love you always",
		"Engraving Line 2": "Bob",
                "Engraving Font": "Tangerine"
        },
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
```json
{
    "order": {
        "id": 20079,
        "status": "awaiting_payment",
        "on_hold_reason": null,
        "store_customer_id": 4294967295,
        "store_order_id": "1548951549",
        "source_id": "1548951549",
        "source_url": "http://sourceurl.com",
        "source_name": "YHMC-5044-01",
        "source_po_number": 999555,
        "packing_slip_url": "http://packingslipurl.com",
        "shipment_notification_url": "http://someurl.com/notification",
        "shipping_method": "standard-us",
        "email": "bob.norman.1548951549@hostmail.com",
        "note": "note on order",
        "test": true,
        "currency": "USD",
        "total_price": "70.90",
        "subtotal_price": "64.95",
        "total_weight": 453,
        "total_tax": "0.00",
        "name": "SHINE-30079",
        "phone": "+12767919935",
        "created_at": "2019-01-31T16:19:10+00:00",
        "updated_at": "2019-01-31T16:19:10+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": 20108,
                "store_line_item_id": "1548951549",
                "sku": "SO-20033",
                "title": "Military Chain (Silver) / No",
                "quantity": 1,
                "price": "39.95",
                "grams": 28,
                "properties": {
                    "print_url": "http://lorempixel.com/100/100/",
                    "Engraving Line 1": "Love you always",
                    "Engraving Line 2": "Bob",
                    "Engraving Font": "Tangerine"
                }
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