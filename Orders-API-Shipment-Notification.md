When there is a change with the fulfillment status of this order, 
we will make a POST request to the order's `shipment_notification_url` you provided when the order was sent to us.

### Payload Example

```
{
  "order": {
    "id": 20039,
    "source_id": "",
    "store_order_id": "1548695778",
    "line_items": [
      {
        "id": 20039,
        "store_line_item_id": "1548695778",
        "sku": "SO-20023",
        "quantity": 1,
        "tracking_company": "USPS",
        "tracking_number": "9400110200881958183792"
      }
    ]
  }
}
```