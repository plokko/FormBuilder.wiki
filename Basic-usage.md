#Basic usage
##Declare a new instance

Create a new **FormBuilder** instance using the *make* command and assign it to a variable
```php
<?php
$fb=FormBuilder::make(['route'=>route('my.destination.route')]);
```
The *make* function accepts the same parameters as **laravelcollective/html** [**Form::open**](https://laravelcollective.com/docs/5.2/html#opening-a-form)

##Declaring the fields
You can then add fields using the requested field type as method name and field name as value
```php
$fb->text('text_field'); //Input field (type=text)
$fb->email('email_field);//Email input field (type=email)
$fb->textarea('message');//Textarea_
```
The form field values are designed to be set with funtion following the [Fluid inteface pattern](https://en.wikipedia.org/wiki/Fluent_interface) like in the following example:
```php
$fb->text('field_required')->required()->addClass('required_field');
```

##Accessing the fields

You can retrieve previusly declared fields by accessing the form as a parameter or array
```php
$fb->field_required->value('My value');
$fb['field_required']->addClass('my-other-class');
```

If you try to access and undeclared field the field will be automatically declared as a text field
```php
$fb->undeclared_field->value(1);
// Equals to: //
$fb->text('undeclared_field')->value(1);
```

* Render the form

To render the form you should first open and close the form using the *openForm()* and *closeForm()* functions, rendering the fields with the *render()* function between them.

```php
{!! $fb->openForm() !!}
    <!--render the fields/-->
    {!! $fb->render() !!}
    
    <!--Add some basic submit buttons-->
    <button type=submit>Submit</button>
    <button type=reset>Reset</button>
    
{!! $fb->closeForm() !!}
```
