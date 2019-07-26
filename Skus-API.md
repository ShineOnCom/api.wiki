## Quick Links

* [**Sku properties**](https://github.com/ShineOnCom/api/wiki/Skus-API-Sku-Properties)

* Orders Endpoints
    
    * [**GET /v1/skus** - Retrieves a list of skus](https://github.com/ShineOnCom/api/wiki/Skus-API-Get-skus)
    * [**GET /v1/skus/{sku_id}** - Retrieves a single sku](https://github.com/ShineOnCom/api/wiki/Skus-API-Get-Sku-By-Id)


## Your Skus

> Skus are available in the `Skus` section in your <a href="https://fulfillment.shineon.com/partner">partner account</a>

Skus represent an instance of a product variant in which orders may be fulfilled. The Sku number, prefaced with `SO-` should be referenced on line items in your <a href="https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order">order create requests</a>.

## Skus and Renders

> Skus `hasMany` Renders

When you `GET` a Sku from our API, it will include a list of `renders`. On many of these renders (ones that aren't plain old images), you can leverage a <a href="https://github.com/ShineOnCom/api/wiki/Renders-API-Make-a-render">render endpoint</a>, in which you may send your artwork and produce a beautiful product render.