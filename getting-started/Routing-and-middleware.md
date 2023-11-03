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
The `->get` is the HTTP method that is used to access the URL. The main methods that are 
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
    // Display login page
    $app->get('/login', LoginPageAction::class)->setName('login-page');
    // Submit login form
    $app->post('/login', LoginSubmitAction::class)->setName('login-submit');
}
```

# Middleware
Middleware is code that is executed before or after a route is invoked. 

![middleware-flowchart](https://github.com/samuelgfeller/slim-example-project/assets/31797204/708e9801-0fb7-4603-b38a-adbbdc2f1687)


Some text








