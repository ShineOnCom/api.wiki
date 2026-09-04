## Quick Links

* [**Order properties**](https://github.com/ShineOnCom/api/wiki/Orders-API-Order-Properties)

* Orders Endpoints
    
    * [**GET /v1/orders** - Retrieves a list of orders](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Orders)
    
    * [**GET /v1/orders/{order_id}** - Retrieves a specific order](https://github.com/ShineOnCom/api/wiki/Orders-API-Get-Single-Order)
    
    * [**POST /v1/orders** - Creating an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order)
   
    * [**POST /v2/orders** - Creating an order with multiple personalizations](https://github.com/ShineOnCom/api/wiki/Orders-API-Creating-an-Order-(V2))
    
    * [**PUT /v1/orders/{order_id}** - Updating an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Updating-an-Order)
            
    * [**POST /v1/orders/{order_id}/hold** - Hold an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#hold-endpoint)

    * [**POST /v1/orders/{order_id}/ready** - Release an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#ready-endpoint)
    
    * [**POST /v1/orders/{order_id}/cancel** - Cancel an order](https://github.com/ShineOnCom/api/wiki/Orders-API-Status#cancel-endpoint)

    * [**POST /v1/orders/{order_id}/remake** - Request a remake](https://github.com/ShineOnCom/api/wiki/Remakes-API)

* [**Shipment Notification**](https://github.com/ShineOnCom/api/wiki/Orders-API-Shipment-Notification)

## Your Orders

> Orders `hasMany` LineItem(s), and LineItem `hasOne` Sku.

You are able to view and manage your orders in the `Orders` section in your <a href="https://fulfillment.shineon.com/">partner admin</a>. If you're not quite ready to take on an integration, you also have the ability to [import a CSV of orders](https://github.com/ShineOnCom/api/wiki/Orders-Import-CSV).