In PayPal SDK, each object representation of JSON in Rest API, is represented as a PayPalModel Object. All these classes lives inside [[ \PayPal\Api | https://github.com/paypal/PayPal-PHP-SDK/tree/master/lib/PayPal ]] namespace. To send/receive any data from PayPal, you need to create an instance of respective PayPalModel, and use functions provided by the object, to make function calls like `create, delete, update, execute, list, etc.`

As we saw in [[ Adding Configurations ]], we created an instance of `CreditCard` and use `set*` methods to insert data into `$creditCard` object. The other ways to inject similar data is as follows:

## JSON String

You could directly pass the JSON string as PayPalModel constructor parameter, and PayPal SDK will fill the information accordingly. You could use `get*` methods to retrieve specific information about the object immediately after that. Here is the example.

```php
$creditCard = new \PayPal\Api\CreditCard(
    '{
    "type": "visa",
    "number": "4417119669820331",
    "expire_month": "11",
    "expire_year": "2019",
    "cvv2": "012",
    "first_name": "Joe",
    "last_name": "Shopper"
    }'
);
// This will print the number
echo $creditCard->getNumber();

```

## Array Object
Similarly, array could be passed too as a constructor parameter to PayPalModel Object, as shown below:

```php
$creditCard = new \PayPal\Api\CreditCard(
    array(
        "type" => "visa",
        "number"=> "4417119669820331",
        "expire_month"=> "11",
        "expire_year"=> "2019",
        "cvv2"=> "012",
        "first_name"=> "Joe",
        "last_name"=> "Shopper"
    )
);
// This will print the number
echo $creditCard->getNumber();
```

This ability to accept multiple data formats allow developers to create instance of PayPalModels with minimal interference.

## Next Step

* [[  File-based-Configurations ]]