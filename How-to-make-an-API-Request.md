### OAuth2
ShineOn API's uses the OAuth2 protocol for authentication.

### Access Token
You should login at [https://fulfillment.shineon.com/partner/login](https://fulfillment.shineon.com/partner/login)

And go to this page: [https://fulfillment.shineon.com/partner/api](https://fulfillment.shineon.com/partner/api)

On this page you can copy your access token.

You can also revoke the current token and generate a new one.

### API Headers
On each request you must set the `Authorization` key with the value:

"Bearer `your_access_token`"

Example:

"Bearer eyJ0eXAiOiJKV1QiLCJ" ...

### API Base URL

[https://api.shineon.com](https://api.shineon.com)

### Test Endpoint
You can call this endpoint to check if everything is working:

[https://api.shineon.com/v1/whoami](https://api.shineon.com/v1/whoami)