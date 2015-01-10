[**composer**](https://getcomposer.org/) is the recommended way to install the SDK. If you do not have composer already installed in your computer, you can download composer using instructions on [Composer Official Website.](https://getcomposer.org/download/). Alternatively, if you prefer not to use Composer, and want to install our SDK, you can do so by [[ doing a direct download | Installation-Direct-Download ]]

Currently, Paypal PHP Rest API SDK is available at [https://packagist.org](https://packagist.org/packages/paypal/rest-api-sdk-php). To use it in your project, you need to include it as a dependency in your project composer.json file.

## Instructions
1. Download [Composer](https://getcomposer.org/download/) if not already installed
2. Go to your project directory. If you do not have one, just create a directory and `cd` in.

    ```sh
mkdir project
cd project
    ```
3. Execute `composer require "paypal/rest-api-sdk-php":* ` on command line. Replace composer with composer.phar if required. It should show something like this:

    ```sh
> composer require "paypal/rest-api-sdk-php":*

./composer.json has been created
Loading composer repositories with package information
Updating dependencies (including require-dev)
- Installing paypal/rest-api-sdk-php (v0.16.1)
Loading from cache

Writing lock file
Generating autoload files
    ```

4. This is how your directory structure would look like
[[/images/tree-composer.jpg]]

## Next Step

- [[ Checkout Samples | Samples ]]