To execute a function of a PHP class that is instantiated by the container
via console commands, a library such as [`symfony/console`](https://symfony.com/doc/current/components/console.html)
can be useful.  

Simple use-cases can be covered by a little PHP script that 
[bootstraps](https://github.com/samuelgfeller/slim-example-project/wiki/Webserver-config-and-bootstrapping#bootstrapping)
the application, retrieves the 
[container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection#dependency-injection-container)
and the required class instance from it and calls the requested function.

File: `bin/console.php`

```php
<?php

// Boot the application
$app = require __DIR__ . '/../config/bootstrap.php';

/** Get the container instance @var Psr\Container\ContainerInterface $container */
$container = $app->getContainer();

// The $argv variable is an array that contains the command-line arguments passed to the script.
// The first element of the $argv array is always the name of the script itself ('bin/console.php').
// array_shift($argv) removes this first element that is not relevant here.
array_shift($argv);

// The now first parameter after the script name that was removed is the class name.
// The second element in the $argv array is the function name.
[$containerKey, $functionName] = $argv;

// Retrieve the instance corresponding to the $containerKey form the container.
$objectInstance = $container->get($containerKey);

// The call_user_func_array function is used to call the specified function on the retrieved instance.
// In this case, it's calling the function specified by $functionName on the object instance.
// The second parameter is an empty array, which means no parameters are passed to the function.
call_user_func_array([$objectInstance, $functionName], []);
```

### Usage
If for example the `SqlSchemaGenerator` class is instantiated the container with the key
`'SqlSchemaGenerator'` like the following:

File `config/container.php`
```php
return [
    // ...
    'SqlSchemaGenerator' => function (ContainerInterface $container) {
        return new \App\Infrastructure\Console\SqlSchemaGenerator(
            $container->get(PDO::class),
            $container->get('settings')['root_dir']
        );
    },
];
```

The `bin/console.php` script can be used to call the `generateSqlSchema` function:
```bash
php bin/console.php SqlSchemaGenerator generateSqlSchema
```

### Composer script
This command could be integrated into the 
[`composer.json` scripts](https://github.com/samuelgfeller/slim-example-project/wiki/Composer-Setup#scripts)
and be executed under an alias.

This script in `composer.json`:
```json
"scripts": {
    "schema:generate": "php bin/console.php SqlSchemaGenerator generateSqlSchema"
}
```
Can be executed like this:
```bash
composer schema:generate
```