### GET /v1/orders/{order_id}

Retrieves a specific order

Examples:
1. [Get a valid order](#example-1---get-a-valid-order)
2. [Get a non-existing order](#example-2---get-a-non-existing-order)

#### Example 1 - Get a valid order

**GET /v1/orders/20018**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "on_hold",
        "customer_id": null,
        "source_id": "test_1548171614",
        "source_url": null,
        "source_name": null,
        "source_po_number": null,
        "packing_slip_url": null,
        "shipment_notification_url": null,
        "email": "test@shineon.com",
        "note": null,
        "test": true,
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30018",
        "phone": null,
        "created_at": "2019-01-22T15:40:14+00:00",
        "updated_at": "2019-01-22T15:40:14+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": "000021548171614",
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
}
```

#### Example 2 - Get a non-existing order

**GET /v1/orders/99999**

Response:
```
{
    "error": "Not Found."
}
```
