## Quick Links

* [**Order properties**](https://github.com/ShineOnCom/api/wiki/Orders-API-Order-Properties)

* Orders Endpoints
    
    * [**GET /v1/orders** - Retrieves a list of orders](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Orders)
    
    * [**GET /v1/orders/{order_id}** - Retrieves a specific order](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Single-Order)
    
    * [**POST /v1/orders/{order_id}/cancel** - Cancel an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Cancel-an-Order)
    
    * [**POST /v1/orders** - Creating an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order)

* [**Shipment Notification**](https://github.com/ShineOnCom/api/wiki/Orders-API-Shipment-Notification)

## Your Orders

> Orders `hasMany` LineItem(s), and LineItem `hasOne` Sku.

You are able to view and manage your orders in the `Orders` section in your <a href="https://fulfillment.shineon.com/">partner admin</a>.