In order to point your application to live payments to PayPal API endpoints, you need to follow two steps:

## 1. Get the live credentials
 Enabled Live Credentials for the appropriate service, by completing the process on your [developer dashboard -> Your App](https://developer.paypal.com/webapps/developer/applications/myapps) as shown below.

[[/images/live-credentials.png]]
## 2. Set your configurations
  * If using [sdk_config.ini](https://github.com/paypal/PayPal-PHP-SDK/wiki/File-based-Configurations), add `mode = live` in the `[Service]` section (a complete example can be found [here](https://gist.github.com/jaypatel512/0af613871ea499985022#file-sdk_config-ini-L20)):
````ini
...
;Service Configuration
[Service]
; can be set to sandbox / live
mode = live
...
````
  * If using [code based configurations](https://github.com/paypal/PayPal-PHP-SDK/wiki/Adding-Configurations), add `mode` as follows:
```php
$apiContext->setConfig(
      array(
        ...
        'mode' => 'live',
        ...
      )
);
``` 
## 3. Profit ...
... with PayPal !