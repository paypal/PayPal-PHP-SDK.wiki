### Seeing an error message similar to this ?
```php
"Getter function for 'payer' in 'PayPal\Api\Payment' class should have a proper return type."
```
##### Solution
- One likely cause of this issue is if `opcache` is enabled to [`REMOVE code comments`](http://php.net/manual/en/opcache.configuration.php#ini.opcache.save-comments) from your file. Please remove the configuration to NOT remove code comments from opcache. 

##### Related Issue
- https://github.com/paypal/PayPal-PHP-SDK/issues/309

##### Explanation
- The reason you are seeing this error is because PHP SDK uses method comments to determine the type of object it should convert the JSON String that is received from PayPal to Model Objects. For e.g.:

```php
/**
     * Source of the funds for this payment represented by a PayPal account or a direct credit card.
     *
     * @param \PayPal\Api\Payer $payer
     * 
     * @return $this
     */
    public function setPayer($payer)
    {
        $this->payer = $payer;
        return $this;
    }
    /**
     * Source of the funds for this payment represented by a PayPal account or a direct credit card.
     *
     * @return \PayPal\Api\Payer
     */
    public function getPayer()
    {
        return $this->payer;
    }
```

The `@return \PayPal\Api\Payer` would let the converter know that the object should be of type `PayPal\Api\Payer` class