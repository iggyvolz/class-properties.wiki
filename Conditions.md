ClassProperties comes with a set of built-in conditions (built on the Hook system) to validate incoming properties.  These can also be used as standalone condition declarations (for example, as a condition for a WHERE clause of a database query).

## EqualTo
The EqualTo condition ensures that the passed value must equal a particular value.

Equality is considered as the following:
* If both values are Identifiable, their identifiers will be checked with the === operator
* Otherwise, if both values are of the same primitive type (float, int, string, bool) they will be checked with the === operator
* Otherwise, an InvalidConditionException is raised

For example, the following asserts that $foo must be equal to 7:
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<EqualTo(7)>>
        private int $foo
    ) {}
}
```

This is most useful when combined with other conditions, or when not used as an attribute.

## Numeric Comparison
The Comparison condition is an abstract condition implements a numeric comparison between two values.

The values to be compared are considered as the following:
* If both values are ints or floats, they will be checked directly with the appropriate operator (PHP will automatically promote an int to float if needed in a comparison)
* Otherwise, an InvalidConditionException is raised

### GreaterThan
The GreaterThan condition is a numeric comparision with the `>` operator.

For example, the following asserts that $foo must be greater than 7:
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<GreaterThan(7)>>
        private int $foo
    ) {}
}
```

### LessThan
The LessThan condition is a numeric comparision with the `<` operator.

For example, the following asserts that $foo must be less than 7:
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<LessThan(7)>>
        private int $foo
    ) {}
}
```

### AtMost
The AtMost condition is a numeric comparision with the `<=` operator.

For example, the following asserts that $foo must be less than or equal to 7:
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<AtMost(7)>>
        private int $foo
    ) {}
}
```

### AtLeast
The AtLeast condition is a numeric comparision with the `>=` operator.

For example, the following asserts that $foo must be greater than or equal to 7:
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<AtLeast(7)>>
        private int $foo
    ) {}
}
```

### Between
The Between condition is an inclusive comparison that ensures that the value must be between two values.

For example, the following asserts that $foo must be at most 7 and at least 4 (that is: 4, 5, 6, or 7)
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<Between(4,7)>>
        private int $foo
    ) {}
}
```

An optional third parameter, `$inclusive` (default: true) can be used to make a comparison exclusive.  For example, the following asserts that $foo must be less than 7 and greater than 4 (that is: 5 or 6):
```php
class Foo extends ClassProperties
{
    public function __construct(
        <<Property>>
        <<Between(4,7, false)>>
        private int $foo
    ) {}
}
```



## Length Comparison
The LengthComparison condition is an abstract condition which implements the comparison between the length of the passed value and a specific length.

All conditions under NumericCondition can be prefixed with Length to provide similar functionality, but operated on the length of the passed string rather than the passed integer or float.

## Matches
The Matches condition is a condition that checks if the passed string matches a regex.

For example, the following asserts that `$foo` must match the regex `/abc.+`/:
```php
class Foo extends ClassProperties
{
    <<Property>>
    <<Matches("/abc.+/")>>
    private string $foo;
}
```

For more information on PHP pattern matching, see the PHP manual page [pcre.pattern](https://www.php.net/pcre.pattern).

## All
The All condition combines multiple conditions and ensures that they all must be true.

For example, the following asserts that $foo must be at most 7 and at least 4 (that is: 4, 5, 6, or 7)

```php
class Foo extends ClassProperties
{
    <<Property>>
    <<All(
        new AtMost(7),
        new AtLeast(4),
    )>>
    private int $foo;
}
```

Multiple conditions placed on one property are automatically combined in an All block, so the following is equivalent to the above example:

```php
class Foo extends ClassProperties
{
    <<Property>>
    <<AtMost(7)>>
    <<AtLeast(4)>>
    private int $foo;
}
```

As such, the All condition is most useful internally, and for combining conditions for other purposes.

## Any
The Any condition combines multiple conditions and ensures that at least one must be true.

The following asserts that `$foo` either matches `"/bin.+/"` or is equal to `"Foo"`.

```php
class Foo extends ClassProperties
{
    <<Property>>
    <<Any(
        new Matches("/bin.+/"),
        new Equal("Foo")
    )>>
    private string $foo;
}
```

## Null conditions
As a special case when used as an attribute, all conditions will bypass the Check method if the value is null.  This allows for types which allow `null` as a type without needing to explicitly check for null on each type:
```php
class Foo extends ClassProperties
{
    <<Property>>
    <<Matches("/foo.+/")>>
    <<NotEmpty>>
    <<MaxLength(8)>>
    private ?string $foo;
}
```
Otherwise, each condition would need to be contained in an `Any(new IsNull(), ...)` wrapper.

## Implementation notes
Classes which introspect conditions (for example, to transform them into a database query) need only handle the following classes:
* EqualTo
* Comparison
* LengthComparison
* All
* Any
* Matches

All other conditions are subclasses of these six classes, and their functionality can be determined from the parent classes.