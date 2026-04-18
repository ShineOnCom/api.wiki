# Publish Product Endpoint

### POST Publish Product

Publishes a product to the authenticated user's store from a product template. Variants and transformations are auto-populated from the template — only `title` and `description` are required.

> **Note:** Products are always queued for creation. The response is returned immediately and the product will be published within a few minutes.

**POST /v1/product_templates/{product_template_id}/publish**

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | string | Yes | Product title (6–255 chars) |
| `description` | string | Yes | Product description / body HTML (min 6 chars) |
| `artwork_url` | string (URL) | conditionally | Required for non-static products. URL to the design image |
| `variants` | array | No | Override prices per variant. If omitted, all published variants publish at their default prices |
| `variants[].product_template_id` | integer | Yes if variants | ID of the variant product template |
| `variants[].price` | numeric | Yes if variants | Retail price for this variant |
| `tags` | string | No | Comma-separated tags e.g. `"gift,necklace"` |
| `last_locale` | string | No | Language code for translations. Defaults to `en`. Supported: `en`, `fr`, `de`, `nl`, `es`, `ja` |
| `store_number` | string | No | Publish to a specific store e.g. `SHOP-100`, `PARTNER-100`. Must be a store the authenticated user owns. Defaults to the store on the API token |

### Example Request

```json
{
    "title": "Forever Love Necklace",
    "description": "A beautiful personalized necklace, perfect for gifting.",
    "artwork_url": "https://cdn.example.com/my-design.png",
    "variants": [
        { "product_template_id": 7,  "price": "39.95" },
        { "product_template_id": 19, "price": "54.95" }
    ],
    "tags": "necklace,gift,personalized",
    "last_locale": "en",
    "store_number": "SHOP-100"
}
```

### Response

```json
{
    "success": true,
    "message": "Forever Love Necklace has been queued. Please allow up to a few minutes for your product to be published.",
    "data": []
}
```

### Error Responses

| Status | Description |
|--------|-------------|
| `422` | Validation failed — `title`, `description` missing or invalid, or artwork required but not provided |
| `403` | `store_number` was provided but the store was not found or does not belong to the authenticated user |
| `406` | Publishing to Etsy is not supported via this endpoint |
