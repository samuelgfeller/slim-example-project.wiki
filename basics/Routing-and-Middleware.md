# Routing

The interaction between the browser and the application occurs via URLs.
When a user visits a website or makes an HTTP request to a specific URL, the routing
system directs that request to the appropriate code or action.   
In essence, routing is the process of associating URLs with specific actions,
allowing the execution of particular logic and the return of a response.

This mapping is done within the `config/routes.php` file. The following is an example
for the login page action.

```php
// Define which action should be invoked when the URL is /login
$app->get('/login', LoginPageAction::class);
```

The `->get` function corresponds to the HTTP method that is used to access the URL.
The main methods that are
being used are `->get` (to retrieve data), `->post` (to create or submit data), `->put`
(to update data) and `->delete` (to delete data).

In the login example, there are 2 separate actions associated with the same URL but
different HTTP methods.

* Display login page (GET-Request)
* Submit login form (POST-Request)

This is the `config/routes.php` file with both actions defined:

```php
use Slim\App;
use App\Application\Action\Authentication\Page\LoginPageAction;
use App\Application\Action\Authentication\Ajax\LoginSubmitAction;

return function (App $app) {
    // Define route that should display the login page and give it a name
    $app->get('/login', LoginPageAction::class)->setName('login-page');
    // Submit login form
    $app->post('/login', LoginSubmitAction::class)->setName('login-submit');
}
```

### Named placeholders 
URLs can also have variable parts. For example if we want to define a route to read
specific clients based on their id, a named placeholder can be used for the `id`. 

```php
$app->get('/clients/{id}', ClientReadPageAction::class);
```
The label `id` can later be accessed via the `$args` array that is passed into the Action `$args['id']`.

The format of the placeholder can be specified as follows `{label:regexPattern}`. For example:
* Alphanumeric variable: `{label}`
* Numeric variable: `{label:[0-9]+}`
* String variable: `{label:[a-zA-Z]+}`

### Route groups
URLs that share the same prefix can be grouped together to keep things clean.
For instance, all URLs that start with `/client` can be grouped together.

```php
$app->group('/clients', function (RouteCollectorProxy $group) {
    $group->get('/{client_id:[0-9]+}', ClientReadPageAction::class)->setName('client-read-page');
    $group->get('', ClientFetchListAction::class)->setName('client-list');
    $group->post('', ClientCreateAction::class)->setName('client-create-submit');
    $group->put('/{client_id:[0-9]+}', ClientUpdateAction::class)->setName('client-update-submit');
    $group->delete('/{client_id:[0-9]+}', ClientDeleteAction::class)->setName('client-delete-submit');
});
```

More on routes in the [Slim 4 documentation](https://www.slimframework.com/docs/v4/objects/routing.html).

# Middleware

Before the HTTP request reaches the Slim Action, it passes through the middleware stack.  
Middlewares are classes that can modify the request and response objects.
They are very handy for tasks that need to be done on every request, such as checking if the user
is authenticated, figuring out the language of the user, or catching errors
and returning the appropriate response.

![middleware-flowchart](https://github.com/samuelgfeller/slim-example-project/assets/31797204/52dc2b3d-86a9-4c55-aaab-9cc98d0c97e7)

### Middleware stack
The middlewares are defined in the file `middleware.php` and are loaded
during the initialization of the app.

The order in which middlewares are defined is crucial as it determines the sequence in which
the middlewares code is executed.

The exact order of execution is explained below.

Few examples in `config/middleware.php`

```php
use Slim\App;

return function (App $app) {
   // Slim internal middleware
    $app->addBodyParsingMiddleware();
    $app->add(\App\Application\Middleware\LocaleMiddleware::class);
    $app->add(\Odan\Session\Middleware\SessionStartMiddleware::class);
    $app->addRoutingMiddleware();
    $app->add(\App\Application\Middleware\ValidationExceptionMiddleware::class);  
    $app->add(\App\Application\Middleware\ErrorHandlerMiddleware::class);
};
```

### Order of execution
Understanding the order of execution is really helpful to understanding how middleware works.

When a request is received, it’s passed to the  `process`  method of the **last middleware in the stack** 
(due to the Last-In-First-Out, or LIFO, order). 

This method can execute some preprocessing code, then it calls `$handler->handle($request)`, 
which is the  `process`  method of the next middleware in the stack (moving towards the **first** middleware 
that was added).
This continues until the first middleware in the stack is reached.  

At this point, the stack begins to unwind.  
The first middleware’s  `process`  method finishes executing and returns a response. 

This response returns back the stack to the next middleware 
(moving towards the **last** middleware that was added), which can then execute some post-processing 
code before returning the response to the next middleware.  
This continues until the response reaches the last middleware, 
which does its post-processing and finally returns the response.

The following example shows the order of execution with 3 middlewares:
```php
class MiddlewareA
{
    public function process($request, $handler)
    {
        // Preprocessing code here
        echo "1 MiddlewareA preprocessing\n";
        $response = $handler->handle($request);
        // Post-processing code here
        echo "1 MiddlewareA postprocessing\n";
        return $response;
    }
}

class MiddlewareB
{
    public function process($request, $handler)
    {
        echo "2 MiddlewareB preprocessing\n";
        $response = $handler->handle($request);
        echo "2 MiddlewareB postprocessing\n";
        return $response;
    }
}

class MiddlewareC
{
    public function process($request, $handler)
    {
        echo "3 MiddlewareC preprocessing\n";
        // No more middleware, so we create a response here
        $response = new Response();
        // Post-processing code here
        echo "3 MiddlewareC postprocessing\n";
        return $response;
    }
}
```
If these middlewares are added to the stack in the order A, B, C and then a request is handled,
the following output is produced:
```
3 MiddlewareC preprocessing
2 MiddlewareB preprocessing
1 MiddlewareA preprocessing
1 MiddlewareA postprocessing
2 MiddlewareB postprocessing
3 MiddlewareC postprocessing
```

### Middleware on a specific route
Sometimes it is necessary to add a middleware to a specific route or route group only.  
For instance, the user should only be able to access and manage clients when authenticated. 
But not every single route needs authentication (e.g. login page, password forgotten page, etc.).  

So middlewares can be added to a route or route group in the `routes.php` file simply
by chaining the `->add` function to the route definition:
```php
$app->group('/clients', function (RouteCollectorProxy $group) {
    // Routes that require authentication
})->add(App\Application\Middleware\UserAuthenticationMiddleware::class);
```
The route group `/api` would need a `CorsMiddleware` to allow cross-origin requests (that come from a
different frontend application).

### Middleware class
Middlewares need to implement the `Psr\Http\Server\MiddlewareInterface` interface.
This interface requires the implementation of the `process` function that takes 2 parameters:
* `$request` of type `Psr\Http\Message\ServerRequestInterface`
* `$handler` of type `Psr\Http\Server\RequestHandlerInterface`

It must return a `Psr\Http\Message\ResponseInterface` object.

The validation exception middleware that catches any `ValidationException` from the
application and transforms it into a JSON response looks like this: 
```php
class ValidationExceptionMiddleware implements MiddlewareInterface
{
    public function __construct(
        private readonly Responder $responder,
    ) {
    }

    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        try {
            // If there is no validation exception, nothing is done and the request is passed to the next middleware
            return $handler->handle($request);
        } catch (ValidationException $validationException) {
            // Create response
            $response = $this->responder->createResponse();

            $responseData = [
                'status' => 'error',
                'message' => $validationException->getMessage(),
                // The error format is already transformed to the format that the frontend expects in the exception.
                'data' => ['errors' => $validationException->validationErrors],
            ];

            return $this->responder->respondWithJson($response, $responseData, 422);
        }
    }
}
```

More on middlewares in the [Slim 4 documentation](https://www.slimframework.com/docs/v4/concepts/middleware.html).
