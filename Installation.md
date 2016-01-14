#Installation (for Laravel 5)
##Requirements
Before proceeding with the installation you need an active version of Laravel 5 whith this modules:
* [**laravelcollective/html**](https://laravelcollective.com/docs/5.1/html#installation)

##Install with composer
1. Require with composer
```shell
composer require plokko/formbuilder
```
and then publish the default views and config files
```shell
php artisan vendor:publish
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
//.....


```