## PUT /v1/orders/{order_id}

Updates an existing order.

### Requirements

This endpoint is __only available__ when the order status is:

- __`on_hold`__
- __`awaiting_payment`__

> __Note:__ Orders that have gone to production can still be updated as long as they are currently on hold. This is useful for fixing invalid personalizations that caused an operator to place the order on hold.

### Request Body

This endpoint requires the __full order payload__. Please reference the [Creating an Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order) documentation for the complete request body structure and validation rules.

### Update Behavior

#### Always Updatable

These fields can be updated regardless of production status:

- `shipping_address` — Full shipping address
- `billing_address` — Full billing address
- `note` — Order notes
- `line_items[].properties` — Personalizations (engravings, custom text, etc.)

#### Updatable Before Production

These fields can only be updated if the order __has not yet gone to production__:

- `line_items[].sku`
- `line_items[].quantity`
- `line_items[].price`

#### Never Updatable

These fields are locked after order creation:

- `store_order_id`
- `line_items[].store_line_item_id`
- `line_items[].store_variant_id`
- `line_items[].store_product_id`


### Updating Personalizations

Line item properties (personalizations like engravings) can be updated even for orders that have gone to production:

```json
{
  "order": {
    "store_order_id": "external-123",
    "shipment_notification_url": "https://your-webhook.com/notify",
    "shipping_address": {
      "name": "John Doe",
      "address1": "123 Main St",
      "city": "New York",
      "zip": "10001",
      "country_code": "US"
    },
    "line_items": [
      {
        "store_line_item_id": "line-item-456",
        "sku": "SO-12345",
        "quantity": 1,
        "properties": {
          "Engraving Line 1": "Updated Text",
          "Engraving Line 2": "New Message"
        }
      }
    ]
  }
}
```

#### Accepted Property Name Formats

Property names can be provided in either human-readable or slugged format. The API will automatically normalize them:

```javascript
engraving_line_1  →  Engraving Line 1
engraving_line_2  →  Engraving Line 2
engraving_font    →  Engraving Font
size_us           →  Size (US)
```

You can also use the display names directly (e.g., `"Engraving Line 1"`).

### Response

__Success (200 OK)__

Returns the updated order object (same structure as the [Get Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Retrieving-Orders) response).

### Error Responses

__404 Not Found__\
Order does not exist or does not belong to your account.

__406 Not Acceptable__

- Order is not in `on_hold` or `awaiting_payment` status
- The `store_order_id` in the request doesn't match the existing order

__422 Unprocessable Entity__\
Missing required fields or validation errors. Check the response body for details.

### Example Request

```bash
curl -X PUT "https://api.shineon.com/v1/orders/12345" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "order": {
      "store_order_id": "external-123",
      "shipment_notification_url": "https://your-webhook.com/notify",
      "shipping_address": {
        "name": "Jane Doe",
        "address1": "456 Oak Ave",
        "city": "Los Angeles",
        "zip": "90001",
        "country_code": "US"
      },
      "line_items": [
        {
          "store_line_item_id": "line-item-456",
          "sku": "SO-12345",
          "quantity": 1,
          "properties": {
            "Engraving Line 1": "Jane",
            "Engraving Line 2": "With Love"
          }
        }
      ]
    }
  }'
```
