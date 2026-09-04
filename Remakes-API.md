## Quick Links

* Remakes Endpoints

    * [**GET /v1/orders/remake-reasons** - Retrieves the list of valid remake reasons](https://github.com/ShineOnCom/api/wiki/Remakes-API#get-v1ordersremake-reasons)

    * [**POST /v1/orders/{order_id}/remake** - Requests a remake for an order](https://github.com/ShineOnCom/api/wiki/Remakes-API#post-v1ordersorder_idremake)

## Remakes

A remake is a free replacement order for items that arrived damaged, arrived wrong, or never arrived at all.

When a remake is accepted we create a **new order** that duplicates the requested line items of the original order, at no charge to you. The remake order then goes through production and ships like any other order.

> Remakes are requested per line item. You may remake all of the items on an order or just some of them.

### Scopes

| Endpoint | Required scope |
| --- | --- |
| `GET /v1/orders/remake-reasons` | `read_orders` |
| `POST /v1/orders/{order_id}/remake` | `write_orders` |

---

## GET /v1/orders/remake-reasons

Retrieves the list of reasons accepted by the remake endpoint. Use the `value` when submitting a remake and the `label` when displaying the reason to a user.

Example:

**GET /v1/orders/remake-reasons**

Response (200 STATUS CODE):
```
{
    "reasons": [
        { "value": "acrylic_base_issue", "label": "Acrylic Base Issue" },
        { "value": "broken_box", "label": "Broken Box" },
        { "value": "broken_product", "label": "Broken Product" },
        { "value": "doming_issue", "label": "Doming Issue" },
        { "value": "empty_package", "label": "Empty Package" },
        { "value": "lost_in_transit", "label": "Lost in transit" },
        { "value": "misaligned_engraving", "label": "Misaligned Engraving" },
        { "value": "misdelivered", "label": "Misdelivered - Delivered to Wrong Address" },
        { "value": "missing_item", "label": "Missing Item" },
        { "value": "printing_issue", "label": "Printing Issue" },
        { "value": "returned_to_sender", "label": "Returned to Sender" },
        { "value": "NOT_SCANNED_LABEL_CREATED_NO_MOVEMENT", "label": "Not scanned, label created, no movement" },
        { "value": "SCANNED_LABEL_CREATED_NO_MOVEMENT", "label": "Scanned, label created, no movement" },
        { "value": "SCANNED_LABEL_CREATED_SOME_MOVEMENT", "label": "Scanned, label created, some movement" },
        { "value": "scratched_item", "label": "Scratched Item" },
        { "value": "tarnish_coating_issue", "label": "Tarnish/Coating Issue" },
        { "value": "wrong_box", "label": "Wrong Box Delivered" },
        { "value": "wrong_design", "label": "Wrong Design" },
        { "value": "wrong_engraving", "label": "Wrong Engraving" },
        { "value": "wrong_message_card", "label": "Wrong Message Card" },
        { "value": "wrong_product", "label": "Wrong Product" },
        { "value": "wrong_variant", "label": "Wrong Variant" }
    ]
}
```

> This list is authoritative. Read it from the endpoint instead of hardcoding it, since reasons can be added or removed.

---

## POST /v1/orders/{order_id}/remake

Requests a remake of one or more line items on an existing order.

`{order_id}` is the ShineOn order `id` returned by [Get Orders](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Orders) and [Get Single Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Single-Order).

### Request Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `reason` | string | yes | One of the `value` entries from `GET /v1/orders/remake-reasons`. |
| `line_items` | array | yes | At least one line item to remake. |
| `line_items[].order_item_id` | integer | yes | The line item `id` from [Get Single Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Single-Order). This is the ShineOn `id`, not your `store_line_item_id`. |
| `line_items[].quantity` | integer | yes | Minimum 1. Cannot exceed the invoiced quantity of that line item. |
| `note` | string | no | Max 255 characters. Describe the problem. Defaults to `B2B API remake request`. |
| `note_src` | string | no | URL of a photo showing the problem. Must point at a readable image. Required only if photo evidence is enabled on your account. |

### Example

**POST /v1/orders/20018/remake**

Request:
```
{
    "reason": "broken_product",
    "note": "Pendant arrived with a cracked coating.",
    "note_src": "https://your-cdn.com/evidence/20018-item-1.jpg",
    "line_items": [
        {
            "order_item_id": 45231,
            "quantity": 1
        }
    ]
}
```

Response (201 STATUS CODE):
```
{
    "original_order_id": "SO-20018",
    "remake_order": {
        "id": 20044,
        "status": "awaiting_payment",
        "name": "SO-20044",
        "line_items": [
            {
                "id": 45999,
                "sku": "SO-12345",
                "quantity": 1,
                "properties": {
                    "Engraving Line 1": "Forever"
                }
            }
        ],
        (...)
    }
}
```

`original_order_id` is the name of the order you remade. `remake_order` is the newly created order, in the same shape described in [Order Properties](https://github.com/ShineOnCom/api/wiki/Orders-API-Order-Properties).

> Track the remake with the returned `id` exactly like any other order. It sends its own shipment notification.

---

## Eligibility

A remake request is rejected unless all of the following are true.

* **The order has shipped**, or production of the order is complete. Orders still in production are not eligible.
* **COD orders have been delivered.**
* **The claim window is open.** See the table below.
* **The line item has not already been remade.** One remake per line item.
* **The requested quantity does not exceed the invoiced quantity** of that line item.
* **Your remake allowance has not been exceeded.**

### Claim Window

The window is measured from the ship date of the order.

| Reason | Can be claimed starting | Expires |
| --- | --- | --- |
| `lost_in_transit`, FedEx | 5 days after ship date | 270 days after ship date |
| `lost_in_transit`, USPS | 15 days after ship date | 60 days after ship date |
| `lost_in_transit`, DHL | 45 days after ship date | 60 days after ship date |
| `lost_in_transit`, other carriers | 15 days after ship date | 60 days after ship date |
| All other reasons | Immediately | 60 days after ship date |

If the order has no ship date yet, the window expires 70 days after the order was invoiced.

---

## Errors

Errors follow the standard [error format](https://github.com/ShineOnCom/api/wiki/Errors).

| Status | Meaning |
| --- | --- |
| 401 | Missing or invalid access token. |
| 403 | The token does not have the required scope. |
| 404 | The order does not exist or does not belong to you. |
| 406 | The order is not eligible for a remake. See [Eligibility](https://github.com/ShineOnCom/api/wiki/Remakes-API#eligibility). |
| 409 | A remake has already been submitted for one of the line items. |
| 422 | The payload is invalid, or a line item is not on this order, or the quantity is too high. |
| 500 | Unexpected error on our side. Retry, and contact support if it persists. |

Examples:
```
// 406 Status Code
{
    "error": "This order is still in production. Remakes are available after production is complete."
}
```

```
// 406 Status Code
{
    "error": "Lost in transit claims are available starting 3/12/2026 (15 days after the ship date)."
}
```

```
// 409 Status Code
{
    "error": "A remake has already been submitted for order item 45231."
}
```

```
// 422 Status Code
{
    "error": "Order item 45231 not found on this order."
}
```

Validation failures return the field errors instead of a single `error` key:
```
// 422 Status Code
{
    "errors": {
        "reason": ["The selected reason is invalid."],
        "line_items": ["The line items field is required."]
    }
}
```
