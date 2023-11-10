After the [routing](https://github.com/samuelgfeller/slim-example-project/wiki/Routing-and-middleware)
is done, a controller or in our case, an action is invoked that responds to the user action.  

Single Action Controller means
that each action class serves a specific purpose or functionality within the application
unlike classic controllers that may comprise multiple actions.

The reason actions are used over controllers is to be in line with the 
[Single Responsibility Principle]()
which states that a class should have only one reason to change and only a single responsibility.  
This cannot be said of a controller, which is responsible for multiple actions.

## Single Responsibility Principle (SRP)

This project strives to follow the five 
[SOLID](https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) 
principles, and the Single Responsibility Principle
is the first one of these principles. It states that a class should have only one reason to change
and only a single responsibility. This cannot be said of a controller, which is responsible for
multiple actions.

Separating each use-case into its own class helps in ensuring that each part of the codebase 
has a clear, focused purpose, making the code more maintainable, understandable and adaptable 
to change.  
Additionally, having a single responsibility, a class or module becomes less likely to be affected
by modifications in other parts of the system and encourages a better separation of concerns.

This will inevitably lead to more classes, but they will be smaller, tailored to exactly one
use-case.  
I find such specific classes easier to find in a project (hint `CTRL + N` in PHPStorm) than 
individual functions in big cluttered classes.

## Action
Simply said, the action receives the request, triggers business logic and returns a response.  

It is responsible for extracting the data from the request such as GET or POST params if there are 
any, calling the Domain service with this optional data and returning the HTTP response.

All logic should be delegated to the domain layer.

### Responder
The client may expect different types of responses depending on the request. 
For example, a page request may expect an HTML response, while an Ajax request a
JSON response or after for instance a login request, a redirect may be expected.

To take this weight off the action, different responders take over the job of building 
HTTP Response in the desired format. This project currently implements three responders:
* `JsonResponder.php`  for Ajax requests
* `RedirectHandler.php` for redirects
* `TemplateRenderer.php` for page requests where PHP-View templates are rendered 

They can be added to the action via 
[Dependency Injection](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-injection) 
and used to build the response.

### Action class example
All action classes have the same `__invoke` method with `$request` and `$response` parameters.  

This is an example of the `ClientCreateAction.php` that should be invoked when a new client should
be created after submitting the form values via an AJAX request:

```php
<?php

namespace App\Application\Action\Client\Ajax;

use App\Application\Responder\JsonResponder;
use App\Domain\Client\Service\ClientCreator;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

final class ClientCreateAction
{
    public function __construct(
        private readonly JsonResponder $jsonResponder,
        private readonly ClientCreator $clientCreator,
    ) {
    }

    public function __invoke(
        ServerRequestInterface $request,
        ResponseInterface $response,
        array $args
    ): ResponseInterface {
        // Extract POST values from the request
        $clientValues = (array)$request->getParsedBody();

        // Call domain service
        // Validation and Authorization exception caught in middlewares
        $insertId = $this->clientCreator->createClient($clientValues);
        
        // Return response built with the jsonResponder
        return $this->jsonResponder->respondWithJson($response, ['status' => 'success', 'data' => null], 201);
    }
}
```

### Catching errors
Sometimes the domain can throw exceptions that require different responses.
For example, if a user tries to log in but the account is locked, the action can
catch this error and return a tailored response. Example can be found in
the `LoginSubmitAction.php`.

For generic errors that may be thrown in different actions and always require a similar 
response (e.g. validation or authorization errors), 
[middlewares](https://github.com/samuelgfeller/slim-example-project/wiki/Routing-and-middleware#middleware) 
can be used to catch the errors and format the response accordingly to take this out of the actions.  
Example: `ClientCreateAction.php`.

## Naming Action Classes
Actions are organized into "Page" and "Ajax" folders based on whether they 
handle page requests or Ajax requests.

The structure looks like this:
```
├── Application
│   ├── Action
│   │    ├── Module 1       # (e.g. Client)
│   │    │   ├── Ajax       # Actions for ajax requests with a json response
│   │    │   ├── Page       # Actions that render pages
│   │    └── etc.
```

The following rules should be taken into consideration when naming action classes:
1. **Use Case Specific**: The action name should clearly indicate the use case it handles.
The name of the resource should be the first word and in singular form (first word to be able to
find it better on a project wide search).  
For example, if an action handles updating a client, it could be named `ClientUpdateAction.php`.
2. **Request Type Specific**: The action name should also indicate the type of request it handles.    
For example, for fetch requests, `Fetch` could be used in the action name like `ClientFetchAction.php`.   
For actions that display a page, the word `Page` should be in the action name like `LoginPageAction.php`.   
Alternatively the word "Show" can also be used as it makes clear that a page is rendered `ShowUserProfileAction.php`. 
4. **Suffix with "Action"**: `Action` at the end of the action names indicates that 
the class is an action.
5. **Prefix with "Api"**: Only for Api requests add `Api` at the beginning of the action name
to indicate that the request is made from another application via this interface.

Based on these guidelines, here are some examples for different types of requests:

- Show page actions: `LoginPageAction.php`, `UserProfilePageAction.php`, `ShowUserProfileAction.php`
- Fetch a collection of data: `ClientFetchListAction.php`, `NoteFetchListAction.php`
- Read, get a specific set of data: `ClientReadAction.php`, `UserReadAction.php`
- Submit/Process requests: `LoginSubmitAction.php`, `PasswordForgottenSubmitEmailAction.php`, 
`NewPasswordResetSubmitAction.php`, `AccountUnlockProcessAction.php`
- Create requests: `ClientCreateAction.php`, `UserCreateAction.php`
- Update requests: `ClientUpdateAction.php`, `NoteUpdateAction.php`
- Delete requests: `ClientDeleteAction.php`, `NoteDeleteAction.php`
- Api requests: `ApiClientCreateAction.php`,

## More on this topic
* [The Beauty of Single Action Controllers - Dries Vints](https://driesvints.com/blog/the-beauty-of-single-action-controllers/).