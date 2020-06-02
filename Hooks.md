The ability to get and set properties is not very powerful on its own.  However, Class Properties introduces hooks which may be executed by other attributes.  These can validate properties before being set, perform optimizations for lazy loading, or synchronize the PHP object's state with an external service.

A hook is a PHP Attribute class (or, for PHP7, a VirtualAttribute class) which implements any of the hooks within iggyvolz\ClassProperties\Hooks.  Before or after the desired operation is run, the specified hook function will be run.

## PreGet
The PreGet operation runs before a `__get` operation on a particular property.
```php
use iggyvolz\ClassProperties\Hooks\PreGet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
class MyPreGetHook implements PreGet
{
    public function runPreGetHook(ClassProperties $target, string $property):void
    {
        echo "I am getting $property on a ".get_class($target)."/";
    }
}
class MyObject extends ClassProperties
{
    <<Property>>
    <<MyPreGetHook>>
    private string $foo="abc";
}
$x = new MyObject();
echo $x->foo; //I am getting foo on a MyObject/abc
```

Particular uses for this hook include:
- Using lazy loading to set the property if it has not already been gathered (ex. from a database)
- Logging property access

## PreSet
The PreSet operation runs before a `__set` operation on a particular property.  It will be passed the value that was passed to it, and may modify the value it returns.
