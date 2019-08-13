### POST /v1/orders/{order_id}/hold

Hold order from being invoiced/produced, changing its status to `on_hold`.

Example:

**POST /v1/orders/20018/hold**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "on_hold",
        "on_hold_reason": null,
        (...)
}
```
