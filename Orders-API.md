## On this page

* [**Order properties**](#order-properties)
* [**Erros**](#errors)
* [**Orders Endpoints**](#endpoints)

### Order properties

<table>
  <tbody>
    <tr>
      <th>Tables</th>
      <th align="center">Are</th>
      <th align="right">Cool</th>
    </tr>
    <tr>
      <td>col 3 is</td>
      <td align="center">right-aligned</td>
      <td align="right">$1600</td>
    </tr>
    <tr>
      <td>col 2 is</td>
      <td align="center">centered</td>
      <td align="right">$12</td>
    </tr>
    <tr>
      <td>zebra stripes</td>
      <td align="center">are neat</td>
      <td align="right">$1</td>
    </tr>
    <tr>
      <td>
        <ul>
          <li>item1</li>
          <li>item2</li>
        </ul>
      </td>
      <td align="center">See the list</td>
      <td align="right">from the first column</td>
    </tr>
  </tbody>
</table>
   
| Property | Description |
| --- | --- |
| billing_address  | ```"billing_address": {

    "address1": "2259 Park Ct",

    "address2": "Apartment 5",

    "city": "Drayton Valley",

    "company": null,

    "country": "Canada",

    "first_name": "Christopher",

    "last_name": "Gorski",

    "phone": "(555)555-5555",

    "province": "Alberta",

    "zip": "T0E 0M0",

    "name": "Christopher Gorski",

    "province_code": "AB",

    "country_code": "CA",

    "latitude": "45.41634",

    "longitude": "-75.6868"

}
```
                     The mailing address associated with the payment method. This address is an optional field that won't be available on orders that do not require a payment method. It has the following properties:
                     
                     address1: The street address of the billing address.
                     address2: An optional additional field for the street address of the billing address.
                     city: The city, town, or village of the billing address.
                     company: The company of the person associated with the billing address.
                     country: The name of the country of the billing address.
                     country_code: The two-letter code (ISO 3166-1 format) for the country of the billing address.
                     first_name: The first name of the person associated with the payment method.
                     last_name: The last name of the person associated with the payment method.
                     latitude: The latitude of the billing address.
                     longitude: The longitude of the billing address.
                     name: The full name of the person associated with the payment method.
                     phone: The phone number at the billing address.
                     province: The name of the region (province, state, prefecture, …) of the billing address.
                     province_code: The two-letter abbreviation of the region of the billing address.
                     zip: The postal code (zip, postcode, Eircode, …) of the billing address. |
| cancel_reason | "cancel_reason": "customer"     
                    The reason why the order was canceled. |                 


### Errors

All errors will return a status code greather than or equal to 400.

The body of the response will have an key "error" with a string as a value.

Examples:
```
// 422 Status Code
{
    "error": "created_at_min: Invalid ISO 8601 date."
}
```

```
// 401 Status Code
{
    "error": "Unauthenticated."
}
```

### Endpoints

* [**GET /v1/orders** - Retrieves a list of orders](#get-v1orders)

* [**GET /v1/orders/{order_id}** - Retrieves a specific order](#get-v1ordersorder_id)

* [**POST /v1/orders/{order_id}/cancel** - Cancels an order](#post-v1ordersorder_idcancel)

* [**POST /v1/orders** - Creates an order](#post-v1orders)

### GET /v1/orders
Retrieves a list of orders.

Examples:
1. [Get all orders](#example-1---retrieve-all-orders)
2. [Get Orders with specified IDs](#example-2---get-orders-with-ids)
3. [Get orders created at after specified date](#example-3---get-orders-with-min-created_at_min)
4. [Get orders with invalid date format](#example-4---get-orders-with-invalid-created_at_min)

Optional query parameters list:

| Query Parameter | Description |
| --- | --- |
| ids  | Retrieve certain orders, specified by a comma-separated list of order IDs. |
| source_ids  | Retrieve certain orders, specified by a comma-separated list of store order IDs. |
| source_po_numbers  | Retrieve certain orders, specified by a comma-separated list of purchase order numbers. |
| limit  | The maximum number of results to show on a page. `(default: 50, maximum: 250)` |
| page  | The page of results to show. `(default: 1)` |
| created_at_min | Show orders created at or after date (format: 2018-03-06T16:15:47-04:00). |
| created_at_max | Show orders created at or before date (format: 2018-03-06T16:15:47-04:00). |
| updated_at_min | Show orders updated at or after date (format: 2018-03-06T16:15:47-04:00). |
| updated_at_max | Show orders updated at or before date (format: 2018-03-06T16:15:47-04:00). |
| status | Show orders with the specified status (`on_hold`, `awaiting_payment`, `in_production`, `shipped`, `cancelled`). |

#### Example 1 - Retrieve all orders

**GET /v1/orders**

Response:
```
{
    "orders": [
        {
            "id": 20019,
            "status": "on_hold",
            "customer_id": null,
            "source_id": "test_1548173905",
            "source_url": null,
            "source_name": null,
            "source_po_number": null,
            "packing_slip_url": null,
            "shipment_notification_url": null,
            "email": "test@shineon.com",
            "note": null,
            "test": true,
            "total_price": "49.95",
            "subtotal_price": "49.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30019",
            "phone": null,
            "created_at": "2019-01-22T16:18:25+00:00",
            "updated_at": "2019-01-22T16:18:25+00:00",
            "cancelled_at": null,
            "cancel_reason": null,
            "line_items": [
                {
                    "id": "000021548173905",
                    "variant_id": "000021548171607",
                    "title": "Biker Heart Pendant Necklace",
                    "quantity": 1,
                    "price": "49.95",
                    "sku": "SO-20021",
                    "variant_title": "Gold Finish Pendant & Necklace",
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
        },
        {
            "id": 20018,
            "status": "on_hold",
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
            "total_price": "39.95",
            "subtotal_price": "39.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30018",
            "phone": null,
            "created_at": "2019-01-22T15:40:14+00:00",
            "updated_at": "2019-01-22T15:40:14+00:00",
            "cancelled_at": null,
            "cancel_reason": null,
            "line_items": [
                {
                    "id": "000021548171614",
                    "variant_id": "000021548171607",
                    "title": "Biker Heart Pendant Necklace",
                    "quantity": 1,
                    "price": "39.95",
                    "sku": 20021,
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
    ]
}
``` 
#### Example 2 - Get orders with IDs

**GET /v1/orders?id=20018**

Response:
```
{
    "orders": [
        {
            "id": 20018,
            "status": "on_hold",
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
            "total_price": "39.95",
            "subtotal_price": "39.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30018",
            "phone": null,
            "created_at": "2019-01-22T15:40:14+00:00",
            "updated_at": "2019-01-22T15:40:14+00:00",
            "cancelled_at": null,
            "cancel_reason": null,
            "line_items": [
                {
                    "id": "000021548171614",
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
    ]
}
```

#### Example 3 - Get orders with min created_at_min

**GET /v1/orders?created_at_min=2019-01-22T15:40:15-01:00**

Response:
```
{
    "orders": [
        {
            "id": 20019,
            "status": "on_hold",
            "customer_id": null,
            "source_id": "test_1548173905",
            "source_url": null,
            "source_name": null,
            "source_po_number": null,
            "packing_slip_url": null,
            "shipment_notification_url": null,
            "email": "test@shineon.com",
            "note": null,
            "test": true,
            "total_price": "49.95",
            "subtotal_price": "49.95",
            "total_weight": 28,
            "total_tax": "0.00",
            "name": "SHINE-30019",
            "phone": null,
            "created_at": "2019-01-22T16:18:25+00:00",
            "updated_at": "2019-01-22T16:18:25+00:00",
            "cancelled_at": null,
            "cancel_reason": null,
            "line_items": [
                {
                    "id": "000021548173905",
                    "variant_id": "000021548171607",
                    "title": "Biker Heart Pendant Necklace",
                    "quantity": 1,
                    "price": "49.95",
                    "sku": "SO-20021",
                    "variant_title": "Gold Finish Pendant & Necklace",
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
    ]
}
```
#### Example 4 - Get orders with invalid created_at_min

**GET /v1/orders?created_at_min=9999-99-99**

Response:
```
{
    "error": "created_at_min: Invalid ISO 8601 date."
}
```


### GET /v1/orders/{order_id}

Retrieves a specific order

Examples:
1. [Get a valid order](#example-1---get-a-valid-order)
2. [Get a non-existing order](#example-2---get-a-non-existing-order)

#### Example 1 - Get a valid order

**GET /v1/orders/20018**

Response:
```
{
    "order": {
        "id": 20018,
        "status": "on_hold",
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
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30018",
        "phone": null,
        "created_at": "2019-01-22T15:40:14+00:00",
        "updated_at": "2019-01-22T15:40:14+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": "000021548171614",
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

#### Example 2 - Get a non-existing order

**GET /v1/orders/99999**

Response:
```
{
    "error": "Not Found."
}
```

### POST /v1/orders/{order_id}/cancel

Cancel an order

**GET /v1/orders/20018/cancel**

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
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30018",
        "phone": null,
        "created_at": "2019-01-22T15:40:14+00:00",
        "updated_at": "2019-01-22T17:02:22+00:00",
        "cancelled_at": "2019-01-22T17:02:22+00:00",
        "cancel_reason": null,
        "line_items": [
            {
                "id": "000021548171614",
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

### POST /v1/orders

Creates an order

Possible Validation errors when creating an order:
- Return a 406 if the Shipment Notification URL is missing
- Return a 406 if the Print SKU is missing
- Return a 422 Unprocessable entity if the body structure is invalid. There should be an "order" wrapper with nested props like "line_items", "shipping_address", "shipment_notification_url",...
- Return a 404 if the Print SKU is not found.
- Return a 406 if the Print URL is missing and the sku requires one
- Return a 422 Unprocessable entity if either Print SKU or Print URL are missing altogether.
- Return a 406 if the address is malformed.

**POST /v1/orders**

Minimal Order Request body:
```
{
  "order": {
      "source_id": "fhwdgads",
      "email": "bob.norman@hostmail.com",
      "shipment_notification_url": "http://url.com/notification",
      "line_items": [
        {
          "sku": "SO-20021",
          "quantity": 1
        }
      ],
      "shipping_address": {
        "name": "Bob Norman",
        "address1": "Chestnut Street 92",
        "city": "Louisville",
        "zip": "40202",
        "country_code": "US"
      }
    }
}
```

Response:
```
{
    "order": {
        "id": 20020,
        "status": "on_hold",
        "customer_id": null,
        "source_id": "fhwdgads",
        "source_url": null,
        "source_name": null,
        "source_po_number": null,
        "packing_slip_url": null,
        "shipment_notification_url": null,
        "email": "bob.norman@hostmail.com",
        "note": null,
        "test": true,
        "total_price": "39.95",
        "subtotal_price": "39.95",
        "total_weight": 28,
        "total_tax": "0.00",
        "name": "SHINE-30020",
        "phone": null,
        "created_at": "2019-01-22T18:22:27+00:00",
        "updated_at": "2019-01-22T18:22:27+00:00",
        "cancelled_at": null,
        "cancel_reason": null,
        "line_items": [
            {
                "id": "000021548176938",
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
            },
            {
                "id": "000021548177484",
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
            },
            {
                "id": "000021548181347",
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
            "first_name": "Bob",
            "address1": "Chestnut Street 92",
            "phone": null,
            "city": "Louisville",
            "zip": "40202",
            "province": null,
            "country": null,
            "last_name": "Norman",
            "address2": null,
            "company": null,
            "name": "Bob Norman",
            "country_code": "US",
            "province_code": null
        },
        "shipping_address": {
            "first_name": "Bob",
            "address1": "Chestnut Street 92",
            "phone": null,
            "city": "Louisville",
            "zip": "40202",
            "province": null,
            "country": null,
            "last_name": "Norman",
            "address2": null,
            "company": null,
            "name": "Bob Norman",
            "country_code": "US",
            "province_code": null
        },
        "fulfillments": []
    }
}
```