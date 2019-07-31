## Import a CSV of Orders

> This article describes how to import orders into your partner account using a CSV

If you not quite ready to jump into a full-fledged integration with ShineOn or OrderDesk. The CSV import feature may serve as a good stop-gap until you're ready to allocate more technical resources.

### In a nutshell

- Export a CSV of orders including line item data with SKU number, an artwork URL and custom properties (if applicable)
- In your [partner admin](https://fulfillment.shineon.com/partner/import), upload the CSV
    - The app will validate your data before it tries to import everything
- Initialize the import, the app will ingest your orders, and provide status
- The import section keeps a history of imports and provides an action menu where you can download tracking information. Alternatively, you are able to download a CSV of all tracking information (with your order references) for a given date span.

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
<th>Context</th>
</tr>
</thead>
<tbody>
<tr>
<td>source_id</td>
<td><pre>ABC12345</pre></td>
<td>Your company's order id delegated to the sale. Not to be confused with the SHINE id order number our services will attach to your record.</td>
</tr>
<tr>
<td>source_line_item_id</td>
<td><pre>EFG67890</pre></td>
<td>You may benefit from supplying a line item id, otherwise we'll generate one for you. Occasionally, our team will ship items for an order in different shipments. Specifying your own line item id here can simplify resolving tracking information for a specific line item later.</td>
</tr>
<tr>
<td>line_item_sku</td>
<td><pre>SO-1234</pre></td>
<td><strong>IMPORTANT: </strong>Must contain valid Sku assigned to your account.</td>
</tr>
<tr>
<td>line_item_quantity</td>
<td><pre>1</pre></td>
<td>Quantity of 0 or less will result in record not being imported.</td>
</tr>
<tr>
<td>line_item_print_url</td>
<td colspan="2">
<pre>https://shineon-cdn-public.s3.amazonaws.com/tests/transparent-example.png</pre>
<p>The artwork URL must accept cross origin requests. If artwork is in a private cdn bucket, the URL must be signed so our servers can download the file.</p>
</td>
</tr>
<tr>
<td>line_item_engraving_line1</td>
<td><pre>Your words here</pre></td>
<td><strong>IMPORTANT: </strong>You must specify a SKU which accepts engraving, personalized engraving comes with an up charge, so specifying the proper SKU is required.</td>
</tr>
<tr>
<td>line_item_engraving_line2</td>
<td><pre>More words here</pre></td>
<td><strong>IMPORTANT: </strong>You must specify a SKU which accepts engraving, personalized engraving comes with an up charge, so specifying the proper SKU is required.</td>
</tr>
<tr>
<td>email</td>
<td><pre>homer@simpsons.com</pre></td>
<td>Buyer's email</td>
</tr>
<tr>
<td>shipping_name</td>
<td><pre>Homer Simipson</pre></td>
<td>Buyer's name</td>
</tr>
<tr>
<td>shipping_address1</td>
<td><pre>742 Evergreen Terrace</pre></td>
<td>Buyer's address</td>
</tr>
<tr>
<td>shipping_city</td>
<td><pre>Springfield</pre></td>
<td>Buyer's city</td>
</tr>
<tr>
<tr>
<td>shipping_city</td>
<td><pre>Springfield</pre></td>
<td>Buyer's city</td>
</tr>
<tr>
<td>shipping_state</td>
<td><pre>MA</pre></td>
<td>Buyer's state or province</td>
</tr>
<tr>
<td>shipping_zip</td>
<td><pre>01020</pre></td>
<td>Buyer's zip or province code</td>
</tr>
<tr>
<td>shipping_country_code</td>
<td><pre>US</pre></td>
<td>Buyer's country code [(alpha-2)](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)</td>
</tr>
</tbody>
</table>

## Additional questions

Please reach out to [api@shineon.com](mailto:api@shineon.com) if you have more questions.