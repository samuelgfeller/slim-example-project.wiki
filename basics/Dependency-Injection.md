### What is dependency injection
When coding, we need a way to access code from other files. For instance, when we want to create
a new user, it makes sense to split the code in different files that are in different layers of
the application. Receiving the user request (**Action**), validating the data (**Service**)
and creating the user in the database (**Repository**) are totally different things and should be handled
by different classes.

In native PHP this can be done with the `require` or `include` statements. But it quickly becomes a mess
and leads to problems because everything required is basically one huge file with all the associated drawbacks.
It's complex, not modular, almost impossible to test, and tough to maintain.

This is where dependency injection and the 
[`autoloader`](https://github.com/samuelgfeller/slim-example-project/wiki/Composer-Setup#Autoloading) 
comes in handy. 

The autoloader allows us to refer to classes via a 
[PSR-4 alias](https://github.com/samuelgfeller/slim-example-project/wiki/Composer-Setup#Autoloading) 
 (such as `App` for `src/`) and the declared `namespace` of the class. 
`App/Namespace/Classname` is an example.  
Instead of using the fully qualified name (which includes the namespace and the class name), 
the class can be referred to just by its classname in the code by declaring it
at the top of the file with the `use` statement.

With dependency injection, we can load the class instances by "injecting"
them directly as arguments into the constructor of the classes that need them.

If we take the user example, we can inject the `UserValidator` and the `UserCreatorRepository`
into the service `UserCreator`.

The reason we can't just create a new instance of repository `new UserCreatorRepository()` 
inside `UserCreator` is that the repository class needs the `QueryFactory` instance which 
holds the database connection with the secret database credentials from the configuration.

File: `src/Domain/User/Service/UserCreator.php`
```php
namespace App\Domain\User\Service;

use App\Domain\User\Repository\UserCreatorRepository;
use App\Domain\User\Service\UserValidator;

final class UserCreator
{
    public function __construct(
        private readonly UserValidator $userValidator,
        private readonly UserCreatorRepository $userCreatorRepository,
    ) {}
}
```

We then easily have access to the injected classes' methods in the entire `UserCreator` 
using  `$this->userValidator` and `$this->userCreatorRepository`.

```php
    /**
    * Simplified version of a create user service function
     */
    public function createUser(array $userValues): bool|int
    {
        $this->userValidator->validateUser($userValues);
        $userId = $this->userCreatorRepository->insertUser($userValues);
        return $userId;
    }
```

### Dependency injection container

This magic is made possible by the DI container library `php-di/php-di` autowiring feature.  

[//]: # (Every class that is injected, comes from the DI container.)

To understand what autowiring is, let's have a look at another example.  

The class `QueryFactory` that is used by the repositories to create SQL queries uses
the `cakephp/databse` `Connection` class to connect to the database:

```php
use Cake\Database\Connection;

final class QueryFactory
{
    public function __construct(public readonly Connection $connection)
    {}
    // ...
}
```
If we take a look at the `Connection` class' constructor, we see that it requires an array `$config`.
```php
class Connection implements ConnectionInterface
{
    public function __construct(array $config)
    {
        // ...
    }
}
```
Now were is this `$config` array supposed to come from and where is the `Connection` instance actually created?

The answer is the DI container. The `container.php` file is a key-value store that holds all the classes 
that manually have to be instantiated. Either because they require a specific configuration or because
more logic is associated with their instantiation like in the case of the `App` class that starts the framework.

The `Connection` class is defined in the container like this, and we can see how the instance is created
with the database config values as argument for the constructor.  
We also can see how settings is also declared in the container and retrieved via `$container->get('settings')`.

File: `config/container.php`
```php
use Cake\Database\Connection;
use Psr\Container\ContainerInterface;


return [
    'settings' => function () {
        return require __DIR__ . '/settings.php';
    },
    // Database connection
    Connection::class => function (ContainerInterface $container) {
        $settings = $container->get('settings')['db'];

        return new Connection($settings);
    },
    
    // ...
];
```
By using the array key `Connection::class` we can inject the class with the `Connection` classname into 
other classes, just like autowired class instances.

Autowiring basically means that the DI container library will automatically create an instance of a class
so that it doesn't have to be manually defined in the `container.php`.
