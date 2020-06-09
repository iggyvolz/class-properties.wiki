The ability to get and set properties is not very powerful on its own.  However, Class Properties introduces hooks which may be executed by other attributes.  These can validate properties before being set, perform optimizations for lazy loading, or synchronize the PHP object's state with an external service.

A hook is a PHP Attribute class (or, for PHP7, a VirtualAttribute class) which implements any of the hooks within iggyvolz\ClassProperties\Hooks.  Before or after the desired operation is run, the specified hook function will be run.

## PreGet
The PreGet operation runs before a `__get` operation on a particular property.
```php
use iggyvolz\ClassProperties\Hooks\PreGet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
<<Attribute>>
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
The PreSet operation runs before a `__set` operation on a particular property.  It will be passed the value of the property (either as the user set or from a previous PreSet hook), and may modify this value for the next hook.
```php
use iggyvolz\ClassProperties\Hooks\PreSet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
<<Attribute>>
class MyPreSetHook implements PreSet
{
    public function runPreSetHook(ClassProperties $target, string $property, &$value):void
    {
        echo "Incoming: $value/";
        if(!is_int($value)) {
            throw new RuntimeException("Value must be an int!");
        }
        $value++;
        echo "Outgoing: $value";
    }
}
class MyObject extends ClassProperties
{
    <<Property>>
    <<MyPreSetHook>>
    private int $foo=8;
}
$x = new MyObject();
echo $x->foo; // 8
$x->foo = 1; // Incoming: 1/Outgoing: 2
echo $x->foo; // 2
```
Particular uses for this hook include:
- Validating user input
- Transforming user input (ex. inputting a string and saving internally as an int)

## PostGet
The PostGet operation runs after a `__get` operation on a particular property.  It will be passed the value of the property (either as was set on the object or from a previous PostGet hook), and may modify this value for the next hook.
```php
<<Attribute>>
use iggyvolz\ClassProperties\Hooks\PostGet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
class MyPostGetHook implements PostGet
{
    public function runPostGetHook(ClassProperties $target, string $property, &$value):void
    {
        echo "Incoming: $value/";
        if(!is_int($value)) {
            throw new RuntimeException("Value must be an int!");
        }
        $value++;
        echo "Outgoing: $value/";
    }
}
class MyObject extends ClassProperties
{
    <<Property>>
    <<MyPostGetHook>>
    private int $foo=8;
}
$x = new MyObject();
echo $x->foo; // Incoming: 8/Outgoing: 9/9
$x->foo = 1;
echo $x->foo; // Incoming: 1/Outgoing: 2/2
```
Particular uses for this hook include:
- Validating output before being returned to the user (similar to PreSet)
- Transforming output before returning to the user (ex. turning a value's internal representation into a better external representation)

## PostSet
The PostSet operation runs after a `__set` operation on a particular property.  It will be passed the value of the property as the variable was set to, but may not alter this value.
```php
<<Attribute>>
use iggyvolz\ClassProperties\Hooks\PostSet;
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
class MyPostSetHook implements PostSet
{
    public function runPostSetHook(ClassProperties $target, string $property, $value):void
    {
        if(!is_int($value)) {
            throw new RuntimeException("Value must be an int!");
        }
        echo "Value: $value";
    }
}
class MyObject extends ClassProperties
{
    <<Property>>
    <<MyPostSetHook>>
    private int $foo=8;
}
$x = new MyObject();
$x->foo = 1; // Value: 1
echo $x->foo; // 1
```

Particular uses for this hook include:
- Logging property access
- Internal object state manipulation (ex. marking a property as "dirty")