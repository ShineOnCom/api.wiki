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
            <p> The mailing address associated with the payment method.</p>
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
        <td>cancelled_at<p><em>READ-ONLY</em></p></td>
        <td>
            <pre>"cancelled_at": null</pre>
            <p>The date and time ( ISO 8601 format) when the order was canceled.</p>
        </td>
    </tr>

    <tr>
        <td>cancelled_at<p><em>READ-ONLY</em></p></td>
        <td>
            <pre>"cancelled_at": null</pre>
            <p>The date and time ( ISO 8601 format) when the order was canceled.</p>
        </td>
    </tr>

    <tr>
        <td>closed_at<p><em>READ-ONLY</em></p></td>
        <td>
            <pre>"closed_at": "2019-01-10T11:00:00-05:00"</pre>
            <p>The date and time ( ISO 8601 format) when the order was closed.</p>
        </td>
    </tr>

    <tr>
        <td>created_at<p><em>READ-ONLY</em></p></td>
        <td>
            <pre>"created_at": "2019-01-10T11:00:00-05:00"</pre>
            <p>The date and time ( ISO 8601 format) when the order was created.</p>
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
        <td>customer</td>
        <td>
            <pre>
                "customer": {
                   "id": 207119551,
                   "email": "bob.norman@hostmail.com",
                   "last_order_id": 450789469,
                   "first_name": "Bob",
                   "last_name": "Norman",
                   "phone": "+13125551212",
                   "accepts_marketing": false,
                   "note": null,
                   "created_at": "2012-03-13T16:09:55-04:00",
                   "updated_at": "2012-03-13T16:09:55-04:00",
                 }
             </pre>
            <p>Information about the customer. This value might be null.</p>
        </td>
    </tr>

    </tbody>
</table>