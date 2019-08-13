### Order Status

An order can have the following status:
* `on_hold`
* `awaiting_payment`
* `in_production`
* `shipped`
* `cancelled`



### POST /v1/orders/{order_id}/ready

Flag an order as ready to be invoiced/produced, changing its status to `awaiting_payment`.

Example:

**POST /v1/orders/20018/ready**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "awaiting_payment",
        "on_hold_reason": null,
        (...)
}
```
