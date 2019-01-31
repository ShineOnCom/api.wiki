### GET /v1/orders

Retrieves a list of orders.

Examples:
1. [Get all orders](#example-1---retrieve-all-orders)
2. [Get Orders with specified IDs](#example-2---get-orders-with-ids)
3. [Get orders created after specified date](#example-3---get-orders-with-min-created_at_min)
4. [Get orders with invalid date format](#example-4---get-orders-with-invalid-created_at_min)

Optional query parameters list:

| Query Parameter | Description |
| --- | --- |
| ids  | Retrieve certain orders, specified by a comma-separated list of order IDs. |
| source_ids  | Retrieve certain orders, specified by a comma-separated list of store order IDs. |
| source_po_numbers  | Retrieve certain orders, specified by a comma-separated list of purchase order numbers. |
| limit  | The maximum number of results to show on a page. `(default: 50, maximum: 250)` |
| page  | The page of results to show. `(default: 1)` |
| created_at_min | Show orders created at or after date (format: 2018-03-06T16:15:47-04:00). |
| created_at_max | Show orders created at or before date (format: 2018-03-06T16:15:47-04:00). |
| updated_at_min | Show orders updated at or after date (format: 2018-03-06T16:15:47-04:00). |
| updated_at_max | Show orders updated at or before date (format: 2018-03-06T16:15:47-04:00). |
| status | Show orders with the specified status (`on_hold`, `awaiting_payment`, `in_production`, `shipped`, `cancelled`). |

#### Example 1 - Retrieve all orders

**GET /v1/orders**

Response:
```json
{
    "orders": [
        {
            "id": 20019,
            "status": "on_hold",
            "on_hold_reason": "seller_toggle",
            "store_customer_id": null,
            "store_order_id": "test_1548173905",
            "source_id": "test_1548173905",
            "source_url": null,
            "source_name": null,
            "source_po_number": null,
            "packing_slip_url": null,
            "shipment_notification_url": null,
            "email": "test@shineon.com",
            "note": null,
            "test": true,
            "currency": null,
            "total_price": "49.95",
            "subtotal_price": "49.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30019",
            "phone": null,
            "created_at": "2019-01-22T16:18:25+00:00",
            "updated_at": "2019-01-22T16:18:25+00:00",
            "cancelled_at": null,
            "cancel_reason": null,
            "line_items": [
                {
                    "id": 20018,
                    "store_line_item_id": "000021548173905",
                    "sku": "SO-20022",
                    "title": "Gold Finish Pendant & Necklace",
                    "quantity": 1,
                    "price": "49.95",
                    "grams": 28,
                    "properties": []
                }
            ],
            "billing_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "shipping_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "fulfillments": []
        },
        {
            "id": 20018,
            "status": "cancelled",
            "on_hold_reason": null,
            "store_customer_id": null,
            "store_order_id": "test_1548171614",
            "source_id": "test_1548171614",
            "source_url": null,
            "source_name": null,
            "source_po_number": null,
            "packing_slip_url": null,
            "shipment_notification_url": null,
            "email": "test@shineon.com",
            "note": null,
            "test": true,
            "currency": null,
            "total_price": "39.95",
            "subtotal_price": "39.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30018",
            "phone": null,
            "created_at": "2019-01-22T15:40:14+00:00",
            "updated_at": "2019-01-31T16:07:42+00:00",
            "cancelled_at": "2019-01-31T16:07:42+00:00",
            "cancel_reason": "canceled_by_seller",
            "line_items": [
                {
                    "id": 20017,
                    "store_line_item_id": "000021548171614",
                    "sku": "SO-20021",
                    "title": "Stainless Pendant & Necklace",
                    "quantity": 1,
                    "price": "39.95",
                    "grams": 28,
                    "properties": []
                }
            ],
            "billing_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "shipping_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "fulfillments": []
        }
    ]
}
```

#### Example 2 - Get orders with IDs

**GET /v1/orders?id=20018**

Response:
```json
{
    "orders": [
        {
            "id": 20018,
            "status": "cancelled",
            "on_hold_reason": null,
            "store_customer_id": null,
            "store_order_id": "test_1548171614",
            "source_id": "test_1548171614",
            "source_url": null,
            "source_name": null,
            "source_po_number": null,
            "packing_slip_url": null,
            "shipment_notification_url": null,
            "email": "test@shineon.com",
            "note": null,
            "test": true,
            "currency": null,
            "total_price": "39.95",
            "subtotal_price": "39.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30018",
            "phone": null,
            "created_at": "2019-01-22T15:40:14+00:00",
            "updated_at": "2019-01-31T16:07:42+00:00",
            "cancelled_at": "2019-01-31T16:07:42+00:00",
            "cancel_reason": "canceled_by_seller",
            "line_items": [
                {
                    "id": 20017,
                    "store_line_item_id": "000021548171614",
                    "sku": "SO-20021",
                    "title": "Stainless Pendant & Necklace",
                    "quantity": 1,
                    "price": "39.95",
                    "grams": 28,
                    "properties": []
                }
            ],
            "billing_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "shipping_address": {
                "first_name": "John",
                "address1": "John Doe",
                "phone": null,
                "city": "Louisville",
                "zip": "40202",
                "province": null,
                "country": null,
                "last_name": "Doe",
                "address2": null,
                "company": null,
                "name": "John Doe",
                "country_code": null,
                "province_code": null
            },
            "fulfillments": []
        }
    ]
}
```
#### Example 3 - Get orders with min created_at_min

**GET /v1/orders?created_at_min=2019-01-22T15:40:15-01:00**

Response:
```
{
    "orders": [
        {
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
                        "Engraving Line 2": "Bob"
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
    ]
}
```
#### Example 4 - Get orders with invalid created_at_min

**GET /v1/orders?created_at_min=9999-99-99**

Response:
```
{
    "error": "created_at_min: Invalid ISO 8601 date."
}
```
