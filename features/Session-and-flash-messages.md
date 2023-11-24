Sessions provide a way to retain user information throughout a user's interaction with a website.
Unlike stateless protocols such as HTTP, which doesn't inherently retain information between requests, 
sessions offer a way to associate data with a specific user across multiple page views.

For this project, I've chosen a lightweight session handler that works well with PSR-7 HTTP messages
and PSR-15 middlewares: [`odan/session`](https://github.com/odan/session).

### Setup
There are two interfaces to handle sessions. `SessionManagerInterface` contains the methods to 
handle the session itself and `SessionInterface` the methods to handle the session data.

Both have to be setup in the 
[DI container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection)
in the `config/container.php` file.
```php
SessionManagerInterface::class => function (ContainerInterface $container) {
    return $container->get(SessionInterface::class);
},
SessionInterface::class => function (ContainerInterface $container) {
    $options = $container->get('settings')['session'];
    return new PhpSession($options);
},
```

These are the settings used in this project:  

File `config/env/defaults.php`
```php
$settings['session'] = [
    'name' => 'slim-example-project',
    // 5h session lifetime
    'lifetime' => 18000, // Time in seconds
];
```
For a full list of options see the [documentation](https://odan.github.io/session/v6/).

### Session start middleware
The library provides the `SessionsStartMiddleware` which should be added to the middleware stack
right before the routing middleware after every middleware that might depend on session.  
With the [reversed stack order](https://github.com/samuelgfeller/slim-example-project/wiki/Routing-and-middleware#middleware) 
(LIFO) this ensures that the session is started before middlewares that need it are invoked.  

File `config/middleware.php`
```php
return function (App $app) {
    // ...
    
    $app->add(SessionStartMiddleware::class);
    $app->addRoutingMiddleware();
    // ...
}
```

### Testing

## Flash messages
