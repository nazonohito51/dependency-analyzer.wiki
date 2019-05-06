## `@da-internal`
`@da-internal` can restrict depender of class or class member.

```php
<?php
namespace Your\Some\Namespace;

/**
 * Restrict depender of this class and all class member.
 * @da-internal \App\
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
     * You can restrict depender of public class constant.
     * @da-internal !\App\
     */
    public const SOME_CONSTANT = 'some_constant';

    /**
     * You can restrict depender of public property.
     * @da-internal !\App\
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