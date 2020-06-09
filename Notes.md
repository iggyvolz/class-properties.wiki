## Internal property access
As per PHP documentation, `__get` and `__set` are only called when the property is not normally accessible.  Therefore, when setting a property from within a class, you should call these functions directly if you want the hooks to be called:
```php
use iggyvolz\ClassProperties\Hooks\PreGet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
<<Attribute>>
class MyHook implements PreGet, PreSet
{
    public function runPreGetHook(ClassProperties $target, string $property):void
    {
        echo "PreGet/";
    }
    public function runPreGetHook(ClassProperties $target, string $property, &$value):void
    {
        echo "PreSet/";
    }
}
class MyObject extends ClassProperties
{
    <<Property>>
    <<MyHook>>
    private int $foo=8;
    public function incrementFooNoHook():void
    {
        $this->foo++;
        echo "foo is ".$this->foo;
    }
    public function incrementFooWithHook():void
    {
        $this->__set("foo", $this->__get("foo")+1);
        echo "foo is ".$this->foo;
    }
}
$x = new MyObject();
$x->incrementFooNoHook(); // foo is 9
$x->incrementFooWithHook(); // PreGet/PreSet/foo is 10
```
## Static analysis
Static analysis tools will likely complain about undefined properties.  Therefore, you should also document these properties in the docblock so that they can be understood by these tools:
```php
/**
  * @property int $foo
  */
class MyObject extends ClassProperties
{
    <<Property>>
    private int $foo;
}
```

TODO: A tool to automate this process

## Syntax
Currently, PHP 8's attribute syntax is still under debate.  The `<<Attribute>>` syntax is used in this documentation, as that is the currently approved version.  A proposal exists [shorter_attribute_syntax](https://wiki.php.net/rfc/shorter_attribute_syntax) to use `@@Attribute`, `#[Attribute]`, or `<<Attribute>>`.

VirtualAttributes may (depending on interpretation) violate [PSR-1](https://www.php-fig.org/psr/psr-1/) 2.3 Side Effects