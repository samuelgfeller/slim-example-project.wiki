# Table of Contents

- [Test Concept](#test-concept)
- [Testing Page Actions](#testing-page-actions)
  - [Authenticated page load](#authenticated-page-load)
  - [Unauthenticated page load](#unauthenticated-page-load)
- [Testing Validation](#testing-validation)
- [Testing Authorization](#testing-authorization)
- [Testing Emails](#testing-emails)
- [Testing Logging](#testing-logging)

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
        // Add required database values to correctly display the page
        // Insert authenticated user
        $userId = $this->insertFixturesWithAttributes(new UserFixture())['id'];
        // Insert linked client status
        $clientStatusId = $this->insertFixturesWithAttributes(new ClientStatusFixture())['id'];
        // Insert client linked to user to be sure that the user is permitted to see the client read page
        $clientRow = $this->insertFixturesWithAttributes(
            new ClientFixture(),
            ['user_id' => $userId, 'client_status_id' => $clientStatusId],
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

**Test function**  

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
            new UserFixture(),
            $this->addUserRoleId(['user_role_id' => UserRole::ADVISOR]),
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

**Data provider**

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

## Testing Authorization
Ideally, every single authorization case is tested.   
The permission checks work with 
[hierarchical roles](https://github.com/samuelgfeller/slim-example-project/wiki/Authorization#role-based-access-control).
This means that a user with a higher role can do everything a user with a lower role can do.  
If for each action, the highest non-authorized role and the lowest authorized role are tested, 
all cases are covered.

**Authorization Test Trait**  

User roles are stored in the database and have unique ids that are not known in the data provider.  
Instead of hard coding the user role id, the value of `user_role_id` is provided as 
an Enum case.  

`AuthorizationTestTrait` makes it easy to provide user attributes with the Enum cases as user role like
`['user_role_id' => UserRole::ADMIN]`. In the test function this user role id attribute can be replaced with
the actual correct id with the function `$this->addUserRoleId($userAttr)`.  
Most of the time 2 users have to be inserted, one which is the resource owner and the other the authenticated user.
Both can be inserted with the Enum case as `user_role_id` with the following function:

**Data provider**   

Data providers are an excellent way to provide the user roles of the authenticated user
and possibly other relevant users and data as well as the expected response data.

For some requests, changing or setting certain columns requires
a higher privilege than others. 
These variations should be tested with data providers. 

The requirements for each action are different, but in the following user creation example,
the user role of the user to be created is relevant. 
Depending on this value, it requires a higher or lower privilege from the authenticated user.

File: `tests/Provider/User/UserCreateProvider.php`

```php
<?php

namespace App\Test\Provider\User;

use App\Domain\User\Enum\UserRole;
use App\Domain\User\Enum\UserStatus;
use Fig\Http\Message\StatusCodeInterface;

class UserCreateProvider
{
    public static function userCreateAuthorizationCases(): array
    {
        // Set different user role attributes
        $managingAdvisorAttr = ['user_role_id' => UserRole::MANAGING_ADVISOR];
        $adminAttr = ['user_role_id' => UserRole::ADMIN];
        $advisorAttr = ['user_role_id' => UserRole::ADVISOR];
        $newcomerAttr = ['user_role_id' => UserRole::NEWCOMER];

        $authorizedResult = [
            StatusCodeInterface::class => StatusCodeInterface::STATUS_CREATED,
            'db_changed' => true,
            'json_response' => [
                'status' => 'success',
                'data' => null,
            ],
        ];
        $unauthorizedResult = [
            StatusCodeInterface::class => StatusCodeInterface::STATUS_FORBIDDEN,
            'db_changed' => false,
            'json_response' => [
                'status' => 'error',
                'message' => 'Not allowed to create user.',
            ],
        ];

        return [
            // * Advisor is the highest privilege not allowed to create user
            [ // ? Advisor - create newcomer - not allowed
                'authenticated_user' => $advisorAttr,
                'user_role_of_new_user' => UserRole::NEWCOMER,
                'expected_result' => $unauthorizedResult,
            ],
            // * Managing advisor (lowest privilege allowed to create user)
            [ // ? Managing advisor - create user with role advisor (the highest allowed role) - allowed
                'authenticated_user' => $managingAdvisorAttr,
                'user_role_of_new_user' => UserRole::ADVISOR,
                'expected_result' => $authorizedResult,
            ],
            [ // ? Managing advisor - create user with role managing advisor (the lowest not allowed) - not allowed
                'authenticated_user' => $managingAdvisorAttr,
                'user_role_of_new_user' => UserRole::MANAGING_ADVISOR,
                'expected_result' => $unauthorizedResult,
            ],
            // * Admin
            [ // ? Admin - create user with role admin - allowed
                'authenticated_user' => $adminAttr,
                'user_role_of_new_user' => UserRole::ADMIN,
                'expected_result' => $authorizedResult,
            ],
        ];
    }
    // ...
}
```

**Test function**  

File: `tests/Integration/User/UserCreateActionTest.php`

```php
class UserCreateActionTest extends TestCase
{
    use AppTestTrait;
    use HttpTestTrait;
    use HttpJsonTestTrait;
    use RouteTestTrait;
    use DatabaseTestTrait;
    use DatabaseExtensionTestTrait;
    use FixtureTestTrait;
    use AuthorizationTestTrait;
    
        public function testUserSubmitCreateAuthorization(
        array $authenticatedUserAttr,
        ?UserRole $newUserRole,
        array $expectedResult
    ): void {
        $userRoleFinderRepository = $this->container->get(UserRoleFinderRepository::class);
        // Insert authenticated user and user linked to resource with given attributes containing the user role
        $authenticatedUserRow = $this->insertFixturesWithAttributes(
            new UserFixture(),
            $this->addUserRoleId($authenticatedUserAttr),
        );

        $requestData = [
            'first_name' => 'Danny',
            'surname' => 'Ric',
            'email' => 'daniel.riccardo@notmclaren.com',
            'password' => '12345678',
            'password2' => '12345678',
            'user_role_id' => $newUserRole ? $userRoleFinderRepository->findUserRoleIdByName(
                $newUserRole->value
            ) : $newUserRole,
            'status' => 'unverified',
            'language' => 'en_US',
        ];

        $request = $this->createJsonRequest(
            'POST',
            $this->urlFor('user-create-submit'),
            $requestData
        );
        // Simulate logged-in user by setting the user_id session variable
        $this->container->get(SessionInterface::class)->set('user_id', $authenticatedUserRow['id']);
        $response = $this->app->handle($request);
        // Assert status code
        self::assertSame($expectedResult[StatusCodeInterface::class], $response->getStatusCode());
        // Assert database
        if ($expectedResult['db_changed'] === true) {
            $userDbRow = $this->findLastInsertedTableRow('user');
            // Request data can be taken to assert database as keys correspond to database columns after removing passwords
            unset($requestData['password'], $requestData['password2']);
            $this->assertTableRowEquals($requestData, 'user', $userDbRow['id']);
        } else {
            // Only 1 rows (authenticated user) expected in user table
            $this->assertTableRowCount(1, 'user');
            $this->assertTableRowCount(0, 'user_activity');
        }
        $this->assertJsonData($expectedResult['json_response'], $response);
    }
    
    // ...
}
```


## Testing Emails
The [testing](https://github.com/samuelgfeller/slim-example-project/wiki/Mailing#testing)
section of the mailing chapter details how to test emails sent with the Symfony Mailer.

## Testing Logging
The section 
[asserting logged messages](https://github.com/samuelgfeller/slim-example-project/wiki/Logging#asserting-logged-messages)
contains a list of methods to assert logged messages with the Monolog TestHandler.