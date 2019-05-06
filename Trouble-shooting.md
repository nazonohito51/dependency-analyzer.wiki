## Trouble shooting
### Error has occurred when analyze repository
Every command have verbose option. So use it, check error detail.

`-v`: Display description of exceptions.
`-vv`: Display detail of exception with stack trace.

### Error has occurred when resolving dependency
PHPStan need autoloader (likely `vendor/autoload.php` ) of repository.
So, current working directory is must repository root.

### Rule violation was not detected
#### Define rule by phpdoc(`@da-internal`)
There are two possible causes.

The first possibility is that the dependency is not analyzed correctly.
Output a graph, and check that the analysis result is what you expected.
If it is different, the target code is that can not be statically analyzed, or a bug of this library.

```bash
php vendor/bin/analyze-deps graph --output ./graph.puml ./some/analyze/dir1 ./some/analyze/dir2
```

The second possibility is that this library can not collect phpdoc(`@da-internal`).
Use verify command with `-v` option.
You can check the final rule definition.

```bash
php vendor/bin/analyze-deps verify -v ./some/analyze/dir1 ./some/analyze/dir2
```

If you do not find a rule definition like below, this library have failed to collect phpdoc.
Please adjust the position of phpdoc, or check typo.

```bash
Defined rules:
array (
  'phpdoc in \\Acme\\Domain\\Entities\\User' => 
  array (
    'phpdoc' => 
    array (
      'define' => 
      array (
        'include' => 
        array (
          0 => '\\Acme\\Domain\\Entities\\User',
          1 => '\\Acme\\Domain\\Entities\\User::__construct()',
          2 => '\\Acme\\Domain\\Entities\\User::getPassword()',
        ),
        'exclude' => 
        array (
        ),
      ),
      'depender' => 
      array (
        'include' => 
        array (
        ),
        'exclude' => 
        array (
          0 => '\\',
        ),
      ),
      'extra' => 
      array (
        '\\Acme\\Domain\\Entities\\User' => 
        array (
          'include' => 
          array (
          ),
          'exclude' => 
          array (
            0 => '\\App\\',
          ),
        ),
        '\\Acme\\Domain\\Entities\\User::__construct()' => 
        array (
          'include' => 
          array (
            0 => '\\Acme\\Domain\\Repositories\\',
          ),
          'exclude' => 
          array (
          ),
        ),
        '\\Acme\\Domain\\Entities\\User::getPassword()' => 
        array (
          'include' => 
          array (
            0 => '\\Acme\\Application\\Authenticator',
            1 => '\\Acme\\Application\\UseCases\\GetUserInteractor',
          ),
          'exclude' => 
          array (
          ),
        ),
      ),
    ),
    'other' => 
    array (
      'define' => 
      array (
        'include' => 
        array (
        ),
        'exclude' => 
        array (
          0 => '\\Acme\\Domain\\Entities\\User',
        ),
      ),
    ),
  ),
)
```
