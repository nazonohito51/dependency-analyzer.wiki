In this case

```php
<?php
namespace {
    class Hoge {}
}

namespace Hoge {
    class SomeClass1 {}
    class SomeClass2 {}
}

namespace Hoge\Fuga {
    class SomeClass3 {}
    class SomeClass4 {}
}
```

`['\Hoge']` will only match `Hoge`.

`['\Hoge\\']` will match `Hoge\SomeClass1`, `Hoge\SomeClass2`, `Hoge\Fuga\SomeClass3`, `Hoge\Fuga\SomeClass4`. (`\\` is measure escape string)

`['\Hoge', '\Hoge\\']` will match all classes.

`['\Hoge\\', '!\Hoge\Fuga\SomeClass3']` will match `Hoge\SomeClass1`, `Hoge\SomeClass2`, `Hoge\Fuga\SomeClass4`.

`['\Hoge\\', '!\Hoge\Fuga\\']` will match `Hoge\SomeClass1`, `Hoge\SomeClass2`.

`['\\']` will match all classes.

`['\\', '!\Hoge\SomeClass1']` will match `Hoge`, `Hoge\SomeClass2`, `Hoge\Fuga\SomeClass3`, `Hoge\Fuga\SomeClass4`.

`['!\Hoge\SomeClass1']` will match `Hoge`, `Hoge\SomeClass2`, `Hoge\Fuga\SomeClass3`, `Hoge\Fuga\SomeClass4`.