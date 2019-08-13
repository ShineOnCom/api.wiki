### Order Status

An order can have the following status:
* `on_hold` - order not ready to be invoiced/produced.
* `awaiting_payment` - order ready to be invoiced/produced.
* `in_production` - order in production.
* `shipped` - order was fulfilled.
* `cancelled` - order was cancelled.

**If the order status is currently `on_hold` or `awaiting_payment`** we can change its status by using one of the methods below:
* [Ready Flag](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#ready-flag) - When creating or updating an order.
* [Hold Endpoint](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#hold-endpoint)
* [Ready Endpoint](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#ready-endpoint)
* [Cancel Endpoint](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#cancel-endpoint)

### Ready flag

The **POST /v1/orders** and **PUT /v1/orders/{order_id}** accept a boolean `ready` flag.

Sending `ready: 0` will set the order status to `on_hold`.

Sending `ready: 1` will set the order status to `awaiting_payment`.

Not sending this flag will set the default status of `awaiting_payment`.

### Hold Endpoint

#### POST /v1/orders/{order_id}/hold

Hold order from being invoiced/produced, changing its status to `on_hold`.

Example:

**POST /v1/orders/20018/hold**

Response (200 STATUS CODE):
```
{
    "order": {
        "id": 20018,
        "status": "on_hold",
        "on_hold_reason": "seller_toggle",
        (...)
}
```

### Ready Endpoint

#### POST /v1/orders/{order_id}/ready

Flag an order as ready to be invoiced/produced, changing its status to `awaiting_payment`.

Example:

**POST /v1/orders/20018/ready**

Response (200 STATUS CODE):
```
{
    "order": {
        "id": 20018,
        "status": "awaiting_payment",
        "on_hold_reason": null,
        (...)
}
```

### Cancel Endpoint

#### POST /v1/orders/{order_id}/cancel

Cancel an order, changing its status to `cancelled`.

Example:

**POST /v1/orders/20018/cancel**

Response (200 STATUS CODE):
```
{
    "order": {
        "id": 20018,
        "status": "cancelled",
        "on_hold_reason": null,
        (...)
}
```
