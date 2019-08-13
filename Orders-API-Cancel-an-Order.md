### POST /v1/orders/{order_id}/cancel

Cancel an order, changing its status to `cancelled`.

Example:

**POST /v1/orders/20018/cancel**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "cancelled",
        "on_hold_reason": null,
        (...)
}
```
