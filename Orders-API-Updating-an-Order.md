## PUT /v1/orders/{order_id}

Updates an existing order.

### Requirements

This endpoint is __only available__ when the order status is:

- __`on_hold`__
- __`awaiting_payment`__

> __Note:__ Orders that have gone to production can still be updated as long as they are currently on hold. This is useful for fixing invalid personalizations that caused an operator to place the order on hold.

### Request Body

This endpoint requires the __full order payload__. Please reference the [Creating an Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order) documentation for the complete request body structure and validation rules.

### What Can Be Updated

| Field | Updatable | Notes | |-------|-----------|-------| | `shipping_address` | ✅ Yes | Full address can be changed | | `billing_address` | ✅ Yes | Full address can be changed | | `note` | ✅ Yes | Order notes | | `line_items[].sku` | ✅ Yes | Only if order hasn't gone to production | | `line_items[].quantity` | ✅ Yes | Only if order hasn't gone to production | | `line_items[].price` | ✅ Yes | Only if order hasn't gone to production | | `line_items[].properties` | ✅ Yes | Personalizations can always be updated | | `line_items[].store_line_item_id` | ❌ No | Cannot be changed after creation | | `line_items[].store_variant_id` | ❌ No | Cannot be changed after creation | | `store_order_id` | ❌ No | Cannot be changed after creation |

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

Both human-readable and slugged formats are accepted:

| Slugged Format | Normalized To | |----------------|---------------| | `engraving_line_1` | `Engraving Line 1` | | `engraving_line_2` | `Engraving Line 2` | | `engraving_font` | `Engraving Font` | | `size_us` | `Size (US)` |

### Response

__Success (200 OK)__

Returns the updated order object (same structure as the [Get Order](https://github.com/ShineOnCom/api/wiki/Orders-API-Retrieving-Orders) response).

### Error Responses

| Status | Error | Description | |--------|-------|-------------| | `404` | `Not Found` | Order does not exist or does not belong to your account | | `406` | `Order not updatable` | Order is not in `on_hold` or `awaiting_payment` status | | `406` | `store_order_id mismatch` | The `store_order_id` in the request doesn't match the existing order | | `422` | `Unprocessable Entity` | Missing required fields or validation errors |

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
