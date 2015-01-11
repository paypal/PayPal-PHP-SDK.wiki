Curl is used as our transportation engine for sending Rest API calls. You can configure [Curl options](http://curl.haxx.se/libcurl/c/options-in-examples.html) as follows:

## Configurations
* `http.<CURL_HEADER>`
    * Replace CURL_HEADER with curl constants.
    * e.g. http.CURLOPT_CONNECTTIMEOUT = 30

As you can see, any curl constant that needs to be added, needs to be prefixed with `http.`. 

By default, there are many configurations set by default. By defining any configuration here would override the default.