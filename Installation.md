#Installation (for Laravel 5)
##Requirements
Before proceeding with the installation you need an active version of Laravel 5 whith this modules:
* [**laravelcollective/html**](https://laravelcollective.com/docs/5.2/html#installation)

##Install with composer
1. Require with composer
```shell
composer require plokko/formbuilder
```

2. Add the provider and facades in the app config file
/config/app.php
```php

'providers' => [
    //...
    //FormBuilder//
    plokko\FormBuilder\FormBuilderProvider::class,
    //...
]
//...
'aliases' => [
    //...
    //FormBuilder//
    'FormBuilder'=> plokko\FormBuilder\Facades\FormBuilder::class,
    //...
]
//....
```

3. (Optional) Publish the configuration file

To publish the config file for future customization run the Laravel publish command
```shell
php artisan vendor:publish
```