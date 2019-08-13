### PUT /v1/orders/{order_id}

Updates an order

This endpoint **will only be available** while the order **status is set to**:
 * **`on_hold`** 
 * **`awaiting_payment`**

This endpoint will require the total order payload, so please reference the [create order](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order) section for the request body and validation rules.

If the order is still modifiable this endpoint allows changing the entire order and line_items, for example, its possible to change skus/quantity/prices.

However its not possible to change the `store_line_item_id` on each of the line_items.