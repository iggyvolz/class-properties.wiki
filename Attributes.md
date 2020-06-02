## Property
This attribute marks a private or protected property as a publicly accessible property.
```php
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Property;
class T extends ClassProperties
{
    <<Property>>
    private string $foo;
}
$x = new T();
$x->foo = "bar";
echo $x->foo; // echoes "bar"
```

This is (on its own) equivalent to making the property public.

## ReadOnlyProperty
This attribute marks a private or protected property as a publicly accessible read-only property.
```php
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\ReadOnlyProperty;
class T extends ClassProperties
{
    <<ReadOnlyProperty>>
    private int $foo = 0;
    public function incFoo():void
    {
        $this->foo++;
    }
}
$x = new T();
echo $x->foo; // 0
$x->incFoo();
echo $x->foo; // 1
// $x->foo--; // InvalidArgumentException
```

Internal access to the property not going through `__set` will still be able to set the property as normal, however external write access to the property is not allowed.

## Getter
This attribute marks a custom getter function for a particular property.  When `__get` is invoked for this property, this function will be executed and the return value used.

```php
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Getter;
class T extends ClassProperties
{
    <<Getter("rightnow")>>
    private function getDate():DateTime
    {
        return new DateTime();
    }
}
$x = new T();
var_dump($x->rightnow); // class DateTime#1...
```

## Setter
This attribute marks a custom setter function for a particular property.  When `__set` is invoked for this property, this function will be executed and the return value used.

```php
use iggyvolz\ClassProperties\ClassProperties;
use iggyvolz\ClassProperties\Attributes\Setter;
class T extends ClassProperties
{
    <<Setter("answertolife")>>
    private function answerAllofLife(int $answer):void
    {
        echo "The answer to the universe, life, and everything, is $answer";
    }
}
$x = new T();
$x->answertolife = 42; // The answer to the universe, life, and everything, is 42
```