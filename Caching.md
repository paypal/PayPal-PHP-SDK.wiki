PayPal API SDK now has the ability to cache Access Tokens for multiple request uses. Generally, an access token is valid for approximately 15 min to 8 hours based on security settings by PayPal. However, by default PHP requests a new access token each time a new process/request is made in your website. 

To re-use the access token, if Caching is enabled, we store the access token into a file provided by the cache.FileName option or by using the constant $CACHE_PATH value in PayPal/Cache/AuthorizationCache if the option is omitted/empty.

## Configurations
* `cache.enabled`
    * __Options__ : true, false
    * Enables Caching if true

* `cache.FileName`
    * When using a relative path, the cache file is created relative to the .php file that is the entry point for this request. You can also provide an absolute path here

> __PLEASE NOTE__    
> This is a very good performance improvement, and we would encourage you to set this up properly to reduce the number of calls, to almost 50% on normal use cases. Make sure you have proper write permissions to caching directory on your hosting server.