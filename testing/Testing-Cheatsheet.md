# Test Concept

This is a very minimal test concept covering the most frequent use case of the project.
It is not meant to be exhaustive but to give a general idea of how this project is tested.

* Page actions
    * Authenticated page load
        1. With the highest non-authorized role   
           Expected: 403 Forbidden
        2. With the lowest authorized role as owner (linked to the resource) and the lowest authorized
           as not owner  
           Expected: authenticated user should be able to see the page: status code 200
    * Unauthenticated page load  
      Expected: redirect to login page with correct query parameters to redirect back to the previous page
* Ajax resource loading (e.g. notes on client read page)
    * Authenticated loading
        1. With the highest non-authorized role -> Expected: 403 Forbidden
        2. With the lowest authorized role -> Expected: 200 OK and soft deleted resource is not response
        3. With each role that receives a different variation of the data to assert the difference
           (e.g. `privilege` for authenticated user)
    * Unauthenticated load   
      Expected: 401 Unauthorized and login url in response body with correct query parameters that include url
      to the previous page
* Ajax resource creation / modification / deletion
    * Authenticated creation / modification / deletion submission
        * Authorization (privilege): creation / modification / deletion submit with each different user role
            1. Each role as resource owner (main linked resource owner for creation)
            2. Highest non-authorized role and lowest authorized role NOT being owner
            3. Any other user role that has a different expected behaviour and is relevant to test
        * Validation: as authorized user but invalid form submission (does not apply for deletion)
            1. With every different kind of possible validation error for each field
    * Unauthenticated submission
      Expected: 401 Unauthorized and login url in response body with correct query parameters that
      include url to the previous page

# Test Cases

For more complete examples, real test cases from the project are used to illustrate the different
cases.

The test setup and how the test traits are used is detailed in [Writing Tests]().

## Testing Page Actions

To test that the pages
[rendered by the server](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering)
load correctly, the expected status code from the response can be asserted.

### Authenticated page load

```php
namespace App\Test\Integration\Client;

use App\Test\Fixture\ClientFixture;
use App\Test\Fixture\ClientStatusFixture;
use App\Test\Fixture\UserFixture;
use App\Test\Traits\AppTestTrait;
use App\Test\Traits\FixtureTestTrait;
use Fig\Http\Message\StatusCodeInterface;
use Odan\Session\SessionInterface;
use PHPUnit\Framework\TestCase;
use Selective\TestTrait\Traits\DatabaseTestTrait;
use Selective\TestTrait\Traits\HttpTestTrait;
use Selective\TestTrait\Traits\RouteTestTrait;


class ClientReadPageActionTest extends TestCase
{
    use AppTestTrait;
    use HttpTestTrait;
    use RouteTestTrait;
    use DatabaseTestTrait;
    use FixtureTestTrait;

    public function testClientReadPageActionAuthenticated(): void
    {
        // Insert linked and authenticated user
        $userId = $this->insertFixturesWithAttributes([], new UserFixture())['id'];
        // Insert linked client status
        $clientStatusId = $this->insertFixturesWithAttributes([], new ClientStatusFixture())['id'];
        // Add required database values to correctly display the page
        $clientRow = $this->insertFixturesWithAttributes(
            ['user_id' => $userId, 'client_status_id' => $clientStatusId],
            new ClientFixture()
        );
        // Create request to client read page
        $request = $this->createRequest('GET', $this->urlFor('client-read-page', ['client_id' => $clientRow['id']]));
        // Simulate logged-in user by setting the user_id session variable
        $this->container->get(SessionInterface::class)->set('user_id', $userId);

        $response = $this->app->handle($request);
        // Assert 200 OK
        self::assertSame(StatusCodeInterface::STATUS_OK, $response->getStatusCode());
    }
        
    // ...
}
```

### Unauthenticated page load

```php
    // ... 
    
    public function testClientReadPageActionUnauthenticated(): void
    {
        // Request route to client read page while not being logged in
        $requestRoute = $this->urlFor('client-read-page', ['client_id' => '1']);
        $request = $this->createRequest('GET', $requestRoute);
        $response = $this->app->handle($request);
        // Assert 302 Found redirect to login url
        self::assertSame(StatusCodeInterface::STATUS_FOUND, $response->getStatusCode());

        // Build expected login url with redirect to initial request route as UserAuthenticationMiddleware.php does
        $expectedLoginUrl = $this->urlFor('login-page', [], ['redirect' => $requestRoute]);
        self::assertSame($expectedLoginUrl, $response->getHeaderLine('Location'));
    }
    
    // ...
```

## Testing Validation

[Data providers](https://github.com/samuelgfeller/slim-example-project/wiki/Writing-Tests#data-providers)
allow the same validation test function to be run with every
possible validation error for each field.

### Test function
File: `tests/Integration/User/UserUpdateActionTest.php`

```php
    // ... 
    use AppTestTrait;
    use HttpTestTrait;
    use HttpJsonTestTrait;
    use FixtureTestTrait;
    use AuthorizationTestTrait;
    
    /**
     * Test user submit invalid update data.
     *
     * @dataProvider \App\Test\Provider\User\UserUpdateProvider::invalidUserUpdateCases()
     *
     * @param array $requestBody
     * @param array $jsonResponse
     */
    public function testUserSubmitUpdateInvalid(array $requestBody, array $jsonResponse): void
    {
        // Insert user that is allowed to change content (advisor owner)
        $userRow = $this->insertFixturesWithAttributes(
            // Replace user_role_id enum case with database id with AuthorizationTestTrait function addUserRoleId()
            $this->addUserRoleId(['user_role_id' => UserRole::ADVISOR]),
            new UserFixture()
        );

        $request = $this->createJsonRequest(
            'PUT', $this->urlFor('user-update-submit', ['user_id' => $userRow['id']]), $requestBody
        );
        
        // Simulate logged-in user by setting the user_id session variable
        $this->container->get(SessionInterface::class)->set('user_id', $userRow['id']);
        $response = $this->app->handle($request);
        // Assert 200 OK
        self::assertSame(StatusCodeInterface::STATUS_UNPROCESSABLE_ENTITY, $response->getStatusCode());
        // database must be unchanged
        $this->assertTableRowEquals($userRow, 'user', $userRow['id']);
        $this->assertJsonData($jsonResponse, $response);
    }
 
    // ...
```

### Data Provider

File: `tests/Provider/User/UserUpdateProvider.php`

```php
<?php

namespace App\Test\Provider\User;

class UserUpdateProvider
{
    public static function invalidUserUpdateCases(): array
    {
        return [
            'minlength' => [
                'request_body' => [
                    'first_name' => 'n',
                    'surname' => 'n',
                    'email' => 'new.email@tes$t.ch',
                    'status' => 'non-existing',
                    'user_role_id' => 99,
                    'theme' => 'invalid',
                ],
                'json_response' => [
                    'status' => 'error',
                    'message' => 'Validation error',
                    'data' => [
                        'errors' => [
                            'first_name' => [0 => 'Minimum length is 2'],
                            'surname' => [0 => 'Minimum length is 2'],
                            'email' => [0 => 'Invalid email'],
                            'status' => [0 => 'Invalid option'],
                            'user_role_id' => [0 => 'Invalid option'],
                            'theme' => [0 => 'Invalid option'],
                        ],
                    ],
                ],
            ],
            'maxlength' => [
                'request_body' => [
                    'first_name' => str_repeat('i', 101),
                    'surname' => str_repeat('i', 101),
                    'email' => 'new.email.@test.ch',
                ],
                'json_response' => [
                    'status' => 'error',
                    'message' => 'Validation error',
                    'data' => [
                        'errors' => [
                            'first_name' => [0 => 'Maximum length is 100'],
                            'surname' => [0 => 'Maximum length is 100'],
                            'email' => [0 => 'Invalid email'],
                        ],
                    ],
                ],
            ],
        ];
    }
    // ...
}
```


## Testing Emails

## Testing Authorization Cases

user linked and authenticated

### Provider

### Insert users

