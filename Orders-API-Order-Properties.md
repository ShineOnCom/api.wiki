<table>
    <tbody>
    <tr>
        <td>billing_address</td>
        <td>
<pre>
"billing_address": {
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
</pre>
            <p>The billing address associated with the payment method.</p>
        </td>
    </tr>
    <tr>
        <td>cancel_reason</td>
        <td>
            <pre>"cancel_reason": "customer"</pre>
            <p>The reason why the order was canceled.</p>
        </td>
    </tr>
    <tr>
        <td>cancelled_at<p><em>read-only</em></p></td>
        <td>
            <pre>"cancelled_at": null</pre>
            <p>The date and time (ISO 8601 format) when the order was canceled.</p>
        </td>
    </tr>
    <tr>
        <td>cancelled_at<p><em>read-only</em></p></td>
        <td>
            <pre>"cancelled_at": null</pre>
            <p>The date and time ( ISO 8601 format) when the order was canceled.</p>
        </td>
    </tr>
    <tr>
        <td>client_details<p><em>read-only</em></p></td>
        <td>
<pre>
"client_details": {
   "accept_language": "en-US,en;q=0.9",
   "browser_height": 1320,
   "browser_ip": "216.191.105.146",
   "browser_width": 1280,
   "session_hash": "9ad4d1f4e6a8977b9dd98eed1e477643",
   "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/62.0.3202.94 Safari/537.36"
}
</pre>
            <p>Information about the browser that the customer used when they placed their order.</p>
        </td>
    </tr>
    <tr>
        <td>closed_at<p><em>read-only</em></p></td>
        <td>
            <pre>"closed_at": "2019-01-10T11:00:00-05:00"</pre>
            <p>The date and time (ISO 8601 format) when the order was closed.</p>
        </td>
    </tr>
    <tr>
        <td>created_at<p><em>read-only</em></p></td>
        <td>
            <pre>"created_at": "2019-01-10T11:00:00-05:00"</pre>
            <p>The date and time (ISO 8601 format) when the order was created.</p>
        </td>
    </tr>
    <tr>
        <td>currency</td>
        <td>
            <pre>"currency": "USD"</pre>
            <p>The three-letter code (ISO 4217 format) for the shop currency.</p>
        </td>
    </tr>
    <tr>
        <td>email</td>
        <td>
            <pre>"email": "bob.norman@hostmail.com"</pre>
            <p>The customer's email address.</p>
        </td>
    </tr>
    <tr>
        <td>fulfillments</td>
        <td>
<pre>
"fulfillments": [
    {
        "id": 255858046,
        "order_id": 450789469,
        "status": "processed",
        "ship_date": "ship_date",
        "tracking_company": null,
        "tracking_number": "1Z2345",
        "created_at": "2012-03-13T16:09:54-04:00",
        "updated_at": "2012-05-01T14:22:25-04:00"
    }
]
</pre>
            <p>A list of fulfillments associated with the order.</p>
        </td>
    </tr>
    <tr>
        <td>fulfillment_status</td>
        <td>
<pre>
"fulfillment_status": "fulfilled"
</pre>
            <p>The order's status in terms of fulfilled line items. Valid values:</p
            <ul>  
               <li>`null`: None of the line items in the order have been fulfilled.</li>
               <li>`partial`: At least one line item in the order has been fulfilled.</li>
               <li>`fulfilled`: Every line item in the order has been fulfilled.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>id<p><em>read-only</em></p></td>
        <td>
            <pre>"id": 450789469</pre>
            <p>ShineOn's order ID.</p>
        </td>
    </tr>
    <tr>
        <td>
            landing_site
            <p><em>read-only</em></p>
        </td>
        <td>
            <pre>"landing_site": "http://www.example.com?source=abc"</pre>
            <p>The URL for the page where the buyer landed when they entered the shop.</p>
        </td>
    </tr>
    <tr>
        <td>
            line_items
            <p><em>required</em></p>
        </td>
        <td>
<pre>
"line_items": [
    {
      "id": 20099,
      "store_line_item_id": "103154",
      "sku": "SO-20034",
      "title": "Military Chain (Silver) / Yes",
      "quantity": 1,
      "price": "54.95",
      "grams": 28,
      "properties": {
        "print_url": "http://all-things-sloth.com/wp-content/uploads/2017/04/Smart-pal-frog-250x300.jpg",
        "Engraving Line 1": "Test line 1",
        "Engraving Line 2": "Test line 2"
      }
    }
]
</pre>
            <p>See [Line Item Properties](https://github.com/ShineOnCom/api/wiki/Orders-API-Line-Item-Properties) for more details.</p> 
        </td>
    </tr>
    <tr>
        <td>name</td>
        <td>
            <pre>"name": "SHINE-30019"</pre>
            <p>The order "SHINE" name.</p>
        </td>
    </tr>
    <tr>
        <td>note</td>
        <td>
            <pre>"note": "same order note"</pre>
            <p>An optional note that a shop owner can attach to the order.</p>
        </td>
    </tr>
    <tr>
        <td>status</td>
        <td>
            <pre>"status": "awaiting_payment"</pre>
            <p>The order status. Possible values are:
            * `on_hold` - order not ready to be invoiced/produced.
            * `awaiting_payment` - order ready to be invoiced/produced.
            * `in_production` - order in production.
            * `shipped` - order was fulfilled.
            * `cancelled` - order was cancelled.
            </p>
        </td>
    </tr>
    <tr>
        <td>store_customer_id</td>
        <td>
            <pre>"store_customer_id": "123"</pre>
            <p>The store's customer_id.</p>
        </td>
    </tr>
    </tbody>
</table>