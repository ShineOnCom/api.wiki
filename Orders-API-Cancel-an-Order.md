### POST /v1/orders/{order_id}/cancel

Cancel an order

Example:

**POST /v1/orders/20018/cancel**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "cancelled",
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
        "currency": null,
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30018",
        "phone": null,
        "created_at": "2019-01-22T15:40:14+00:00",
        "updated_at": "2019-01-28T15:50:46+00:00",
        "cancelled_at": "2019-01-28T15:50:46+00:00",
        "cancel_reason": "canceled_by_seller",
        "line_items": [
            {
                "id": 20017,
                "store_line_item_id": "000021548171614",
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
