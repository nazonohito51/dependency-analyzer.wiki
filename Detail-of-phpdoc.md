## `@da-internal`
`@da-internal` can restrict depender to access class or class member.

```php
<?php
namespace Your\Some\Namespace;

/**
 * Restrict to access this class and class member.
 * @da-internal \Acme\
 */
class SomeClass
{
    /**
     * Restrict to use `new SomeClass();`.
     * @da-internal \Acme\Domain\Repositories\
     */
    public function __construct()
    {
        // ...
    }

    /**
     * Restrict to access public class constant.
     * @da-internal \Acme\Application\SomeClass1
     */
    public const SOME_CONSTANT = 'some_constant';

    /**
     * Restrict to access public property.
     * @da-internal \Acme\Application\SomeClass1
     */
    public $someProperty;

    /**
     * You can define multiple.
     * @da-internal \Acme\Application\SomeClass2
     * @da-internal \Acme\Application\SomeClass3
     */
    public function someMethod1()
    {
        // ...
    }

    /**
     * In this case, only SomeClass4 is restricted, others are not.
     * @da-internal !\Acme\Application\SomeClass4
     */
    public function someMethod2()
    {
        // ...
    }

    /**
     * You can write FQSEN, too.
     * @da-internal \Acme\Application\SomeClass5::someMethod()
     */
    public function someMethod3()
    {
        // ...
    }
}
```

## `@api`
## `@internal`
TBD...
PSR-5 compatible.

## `@package`
TBD...
PSR-5 compatible.

## `@uses`
TBD...
PSR-5 compatible.