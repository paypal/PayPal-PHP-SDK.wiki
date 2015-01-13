Logging allows developers to track activities happening inside the code. You could enable logging for PayPal SDK. The instructions to enable logging, or any other configuration is described in [[ Adding Configuration Tutorial | Adding-Configurations]]

## WARNING
> Please note that logging with FINE level prints request, response and headers irrespective of mode. Please make sure you use ERROR or WARN level for live environments, and use FINE with extreme caution.

## Configurations
* `log.LogEnabled`
    * __Options__ : true, false
    * Enables Logging

* `log.FileName`
    * When using a relative path, the log file is created relative to the .php file that is the entry point for this request. You can also provide an absolute path here

* `log.logLevel`
    * Logging level can be one of FINE, INFO, WARN or ERROR. Logging is most verbose in the 'FINE' level and decreases as you proceed towards ERROR. WARN or ERROR would be a recommended option for live environments.