```php
<?php

return [
    'my dependency rule' => [
        'commands' => [
            'define' => ['\DependencyAnalyzer\Commands\\'],
            'description' => 'CLI application commands. Control CLI input/output.',
            'public' => [],
            'depender' => ['!\DependencyAnalyzer\\']
        ],
        'dependency_dumper' => [
            'define' => ['\DependencyAnalyzer\DependencyDumper', '\DependencyAnalyzer\DependencyDumper\\'],
            'description' => ['Analyze repository, and build DependencyGraph'],
            'public' => ['\DependencyAnalyzer\DependencyDumper', '\DependencyAnalyzer\DependencyDumper\ObserverInterface'],
            'depender' => ['commands']
        ],
        'graph_builder' => [
            'define' => ['\DependencyAnalyzer\DependencyGraphBuilder', '\DependencyAnalyzer\DependencyGraphBuilder\\'],
            'description' => ['Build DependencyGraph'],
            'public' => ['\DependencyAnalyzer\DependencyGraphBuilder', '\DependencyAnalyzer\DependencyGraphBuilder\ObserverInterface'],
            'depender' => ['dependency_dumper']
        ],
        'dependency_graph' => [
            'define' => ['\DependencyAnalyzer\DependencyGraph', '\DependencyAnalyzer\DependencyGraph\\'],
            'description' => 'Graph of dependencies between classes. Core of this library.',
            'depender' => ['commands', 'dependency_dumper', 'graph_builder', 'inspectors']
        ],
        'inspectors' => [
            'define' => ['\DependencyAnalyzer\Inspector\\'],
            'description' => 'Inspect DependencyGraph.',
            'depender' => ['commands']
        ],
        'exceptions' => [
            'define' => ['\DependencyAnalyzer\Exceptions\\'],
            'dependee' => ['@php_native', 'PHPParser', 'graph']
        ],
        'SymfonyConsole' => [
            'define' => ['\Symfony\Component\Console\\'],
            'depender' => ['commands']
        ],
        'PHPStan' => [
            'define' => ['\PHPStan\\'],
            'depender' => ['dependency_dumper', 'graph_builder']
        ],
        'PHPParser' => [
            'define' => ['\PhpParser\\'],
            'depender' => ['dependency_dumper', 'exceptions']
        ],
        'graph' => [
            'define' => ['\Fhaculty\Graph\\'],
            'depender' => ['graph_builder', 'dependency_graph', 'inspectors', 'exceptions']
        ]
    ]
];
```

| key | required | description |
|---|---|---|
| define | x | Definition of component. It is defined by array of FQSEN. |
| description |  | Component description. |
| depender |  | Definition of classes that can depend on this component. This is defined by array of FQSEN or component name. |
| dependee |  | Definition of classes that this component can depend on. This is defined by array of FQSEN or component name. |
| public |  | Definition of visibility of this component. If this is defined, other component can only access to public classes. |