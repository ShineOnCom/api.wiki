## Import a CSV of Orders

> This article describes how to import orders into your partner account using a CSV

If you not quite ready to jump into a full-fledged integration with ShineOn or OrderDesk. The CSV import feature may serve as a good stop-gap until you're ready to allocate more technical resources.

### Partner Imports Section

> The [imports section](https://fulfillment.shineon.com/partner/import_order_batches) is available on your partner account under the `Orders` menu. Please [request access](mailto:api@shineon.com) to this feature if you would like to use it.

- View a history of your imports, and their state
- Upload and import a CSV of orders to be sent to production at ShineOn
- Download tracking information for your previous imports (if applicable)
- Upload a zip file of labels for your import

### How it works

- You export a CSV of order and order line item data from your system
    - See criteria below for how to structure your CSV
    - All line items for a order (shipment) must appear on the same CSV
    - Records in your CSV will be grouped by `source_id` to create a single order with our API
- You upload that CSV into the [Imports section](https://fulfillment.shineon.com/partner/import_order_batches) in the ShineOn Partner admin.
- You (optionally) download a new CSV (2 or more days later) from ShineOn of order identifiers and tracking numbers. This may be used to relay the information back into your own system.
- You (optionally) upload labels for the group of orders in your CSV
    - You must contact ShineOn and receive prior authorization if you plan to provide your own shipping labels

### Sample file (min spec)

> Below is the min spec for a sample CSV file which may be uploaded

A raw example of the min spec.

`
source_id,line_item_id,line_item_sku,line_item_quantity,line_item_print_url,line_item_engraving_line1,line_item_engraving_line2,email,shipping_name,shipping_address1,shipping_city,shipping_state,shipping_zip,shipping_country_code
`

And some more context describing each column name

<table>
<thead>
<tr>
<th>Column</th>
<th>Example</th>
</tr>
</thead>
<tbody>
<tr>
<td>source_id</td>
<td>
<pre>ABC12345</pre>
<p><strong>IMPORTANT: </strong>This field is unique to your `order` sent to our API, so multiple records with the same source_id will result in your line items being rolled-up onto the same `order` with ShineOn. Your company's order id delegated to the sale. Not to be confused with the SHINE id order number our services will attach to your record.</p>
</td>
</tr>
<tr>
<td>source_line_item_id</td>
<td>
<pre>EFG67890</pre>
<p>You may benefit from supplying a line item id, otherwise we'll generate one for you. Occasionally, our team will ship items for an order in different shipments. Specifying your own line item id here can simplify resolving tracking information for a specific line item later.</p>
</td>
</tr>
<tr>
<td>line_item_sku</td>
<td>
<pre>SO-1234</pre>
<p><strong>IMPORTANT: </strong>Must contain valid Sku assigned to your account.</p>
</td>
</tr>
<tr>
<td>line_item_quantity</td>
<td>
<pre>1</pre>
<p>Quantity of 0 or less will result in record not being imported.</p>
</td>
</tr>
<tr>
<td>line_item_print_url</td>
<td>
<pre>https://shineon-cdn-public.s3.amazonaws.com/tests/transparent-example.png</pre>
<p>The artwork URL must accept cross origin requests. If artwork is in a private cdn bucket, the URL must be signed so our servers can download the file.</p>
</td>
</tr>
<tr>
<td>line_item_engraving_line1</td>
<td><pre>Your words here</pre>
<p><strong>IMPORTANT: </strong>You must specify a SKU which accepts engraving, personalized engraving comes with an up charge, so specifying the proper SKU is required.</p>
</td>
</tr>
<tr>
<td>line_item_engraving_line2</td>
<td><pre>More words here</pre>
<p><strong>IMPORTANT: </strong>You must specify a SKU which accepts engraving, personalized engraving comes with an up charge, so specifying the proper SKU is required.</p>
</td>
</tr>
<tr>
<td>email</td>
<td>
<pre>homer@simpsons.com</pre>
<p>Buyer's email</p>
</td>
</tr>
<tr>
<td>shipping_name</td>
<td>
<pre>Homer Simipson</pre>
<p>Buyer's name</p>
</td>
</tr>
<tr>
<td>shipping_address1</td>
<td>
<pre>742 Evergreen Terrace</pre>
<p>Buyer's address</p>
</td>
</tr>
<tr>
<td>shipping_city</td>
<td>
<pre>Springfield</pre>
<p>Buyer's city</p>
</td>
</tr>
<tr>
<td>shipping_state</td>
<td>
<pre>MA</pre>
<p>Buyer's state or province</p>
</td>
</tr>
<tr>
<td>shipping_zip</td>
<td>
<pre>01020</pre>
<p>Buyer's zip or province code</p>
</td>
</tr>
<tr>
<td>shipping_country_code</td>
<td>
<pre>US</pre>
<p>Buyer's country code [(alpha-2)](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)</p>
</td>
</tr>
</tbody>
</table>

## Additional questions

Please reach out to [api@shineon.com](mailto:api@shineon.com) if you have more questions.