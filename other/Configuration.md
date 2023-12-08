# Configuration

### Directory
The framework main files are located inside the directory `config/`.   
The project environment configuration values are inside `config/env/`.

### Default values
The default and non-sensitive config values are inside `config/defaults.php`.  
This file should contain all keys even when values are null to act as template 
that will be overwritten by the other configuration files.

### Secret values

Environment-specific secret values are in `config/env/env.php`.    
This file should be added to the `.gitignore` file to not be pushed accidentally.

### Environment specific non-secret values
#### Development
Development env values are in the file `env.dev.php`. This file contains
every non-secret configuration on the development machine such as
error reporting and database name.  
When testing, this file won't be loaded so everything relevant for testing
that is not in or different from `defaults.php` should be to the
`env.test.php` file.

#### Testing
The environment values for integration testing (e.g. database name) are stored inside 
`config/env/env.test.php`.

#### Production
Production env values are in the file `config/env/env.prod.php`. This file contains
every non-secret configuration for the production environment.  
For the production config values to be loaded, the following line has to be in 
the prod secret `env.php`:  
```php
$_ENV['APP_ENV'] = 'prod';
```

### How configuration values are loaded
`config/settings.php` combines and returns all the relevant configuration 
files values.  

They are loaded in this order:  
1. File `config/defaults.php`
2. File `config/env/env.php`
3. Depending on  what `APP_ENV` is defined, the environment-specific file is loaded
   (if `APP_ENV` is "test", it will load `env.test.php`, if it is "dev" it'll load 
   `env.dev.php` and if it's "prod", it'll load `env.prod.php`).

## Access configuration values
This app uses [Dependency Injection](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection) 
and when the source code needs to access a configuration value, it should access it via the `Settings.php` 
class.

This is a utility that provides a way to access configuration values.  
It's not part of the domain logic (the core business logic), but rather supports the domain
which is an infrastructure concern.

File `src/Infrastructure/Utility/Settings.php`
```php
<?php

namespace App\Domain\Utility\Infrastructure;

class Settings
{
    private array $settings;

    public function __construct(array $settings)
    {
        $this->settings = $settings;
    }

    public function get(string $key): mixed
    {
        return $this->settings[$key] ?? null;
    }
}
```

The `Settings` class is instantiated in the `dependencies.php` file and added to the DI container.  

File: `config/dependencies.php`
```php
// ...
Settings::class => function (ContainerInterface $container) {
    return new Settings($container->get('settings'));
},
// ...
```

The `Settings` class can now be injected into any class that needs to access a configuration value.