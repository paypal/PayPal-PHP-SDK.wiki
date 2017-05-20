Since, [v1.7.0](https://github.com/paypal/PayPal-PHP-SDK/releases/tag/v1.7.0), PayPal PHP SDK supports custom logger injection. This allows developers to extend their own logging implementation to PHP SDK. 

### Steps to Implement custom logger

- Create a class implementing [PayPalLogFactory](https://github.com/paypal/PayPal-PHP-SDK/blob/master/lib/PayPal/Log/PayPalLogFactory.php). Look at [PayPalDefaultLogFactory](https://github.com/paypal/PayPal-PHP-SDK/blob/master/lib/PayPal/Log/PayPalDefaultLogFactory.php) for reference. Here is an example CustomLogFactory using Monolog Logger:
```php
    use PayPal\Log\PayPalLogFactory;
    use Psr\Log\LoggerInterface;

    class MonologLogFactory implements PayPalLogFactory
    {

        /**
         * Returns logger instance implementing LoggerInterface.
         *
         * @param string $className
         * @return LoggerInterface instance of logger object implementing LoggerInterface
         */
        public function getLogger($className)
        {
            $logger = new Monolog\Logger($className);
            $logger->pushHandler(new Monolog\Handler\StreamHandler("mail.log"));

            return $logger;
        }
    }
```

- Set `log.AdapterFactory` settings in your `$apiContext->setConfig()` method as shown below:

```php
    $apiContext->setConfig(
        array(
            ...
            'log.LogEnabled' => true,
            'log.FileName' => '../PayPal.log',
            'log.LogLevel' => 'DEBUG',
            'log.AdapterFactory' => 'MonologLogFactory' // Factory class implementing \PayPal\Log\PayPalLogFactory
            ...
        )
    );
```

- Thats it. Run some samples, and see the `mail.log` file getting created and logged with debug messages.
- NOTE: be sure to add `monolog\monolog` as a dependency in composer for this example.