If you wish to integrate paypal webhooks in your website, one part of the setup is to receive webhooks. Creating webhook is not covered here, and could be followed from instruction [here](http://paypal.github.io/PayPal-PHP-SDK/sample/#notifications).


#### Steps
1. Create at least one webhook by either following a sample [here](http://paypal.github.io/PayPal-PHP-SDK/sample/#notifications), or go into [developer docs](https://developer.paypal.com/developer/applications). This needs to be done only once per URL.
2. Make sure to select at least one event type. For testing, try checking all of them. 
3. On the server, when you receive this call, use the `VerifyWebhookSignature` API to validate this webhook event. Please refer to the [API sample](http://paypal.github.io/PayPal-PHP-SDK/sample/#notifications) for more details.
