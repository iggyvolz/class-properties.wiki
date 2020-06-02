Class Properties is a PHP library which uses [PHP Attributes](https://wiki.php.net/rfc/attributes_v2) (polyfilled by [Virtual Attributes](https://github.com/iggyvolz/virtual-attributes) before PHP 8) to provide C#-like property support in PHP.  Instead of:
```php
<?php
class MyClass
{
    private string $myStr;
    public function __construct(string $myStr)
    {
        $this->myStr = $myStr;
    }
    public function __get(string $propertyName)
    {
        switch($propertyName)
        {
            case "myStr":
                return $this->myStr;
            default:
                return null;
        }
    }
}
```
You can write:
```php
<?php
class MyClass
{
    public function __construct(
        <<ReadOnlyProperty>> private string $myStr
    ){}
}
```

Or, in PHP 7, using the VirtualAttributes polyfill:
```php
<?php
class MyClass
{
    // <<ReadOnlyProperty>>
    private string $myStr;
    public function __construct(string $myStr)
    {
        $this->myStr = $myStr;
    }
}
(new ReadOnlyProperty)->addToProperty(MyClass::class, "myStr");
```