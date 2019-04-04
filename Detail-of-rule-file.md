```php
<?php
$commandsComponent = '\DependencyAnalyzer\Commands\\';
$graphBuilderComponent = '\DependencyAnalyzer\DependencyGraph\DependencyGraphBuilder';
$unknownClassReflection = '\DependencyAnalyzer\DependencyDumper\UnknownClassReflection';

return [
    'my dependency rule' => [
        'commands' => [
            'define' => [$commandsComponent],
            'description' => 'CLI application commands. control CLI input/output.',
            'depender' => ['!\DependencyAnalyzer\\'],
        ],
        'dependency_dumper' => [
            'define' => ['\DependencyAnalyzer\DependencyDumper', '\DependencyAnalyzer\DependencyDumper\\', "!{$unknownClassReflection}"],
            'description' => ['Analyze repository, and build DependencyGraph'],
            'depender' => ['commands']
        ],
        'unknown class reflection' => [             // I will remove this component............
            'define' => [$unknownClassReflection],
            'description' => 'temporary component........',
            'depender' => ['dependency_dumper', 'graph_builder']
        ],
        'graph_builder' => [                        // I'm thinking about this component position.
            'define' => [$graphBuilderComponent],
            'description' => ['Build DependencyGraph'],
            'depender' => ['dependency_dumper']
        ],
        'dependency_graph' => [
            'define' => ['\DependencyAnalyzer\DependencyGraph', '\DependencyAnalyzer\DependencyGraph\\', "!{$graphBuilderComponent}"],
            'description' => 'Graph of dependencies between classes. Core of this library.',
            'depender' => ['commands', 'dependency_dumper', 'graph_builder', 'inspectors']
        ],
        'inspectors' => [
            'define' => ['\DependencyAnalyzer\Inspector\\'],
            'description' => 'Inspect DependencyGraph.',
            'depender' => ['commands']
        ],
        'matchers' => [
            'define' => ['\DependencyAnalyzer\Matcher\\'],
            'description' => 'Matcher of class name and rule definition',
            'depender' => ['dependency_graph', 'inspectors']
        ],
        'exceptions' => [
            'define' => ['\DependencyAnalyzer\Exceptions\\'],
            'dependee' => ['@php_native']
        ]
    ]
];
```