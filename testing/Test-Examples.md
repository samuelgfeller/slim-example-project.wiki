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

Real test cases from the slim example project are taken to showcase a wide variety of practical examples.

The test setup and how the test traits are used is detailed in [Writing Tests](https://github.com/samuelgfeller/slim-example-project/wiki/Writing-Tests).

## Testing page actions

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

## Testing validation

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
    #[DataProviderExternal(\App\Test\Provider\User\UserUpdateProvider::class, 'invalidUserUpdateCases')]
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

## Testing authorization
Ideally, every single authorization case is tested.   
The permission checks work with 
[hierarchical roles](https://github.com/samuelgfeller/slim-example-project/wiki/Authorization#role-based-access-control).
This means that a user with a higher role can do everything a user with a lower role can do.  
For each action, the highest non-authorized role and the lowest authorized role are tested; 
this covers all cases.

**Authorization test trait**  

User roles are stored in the database and have unique ids that are not known in the data provider.  
As explained in the section 
[Inserting fixtures with user roles](https://github.com/samuelgfeller/slim-example-project/wiki/Writing-Tests#inserting-fixtures-with-user-roles---authorizationtesttrait)
the `user_role_id` can be provided as an Enum case such as `['user_role_id' => UserRole::ADMIN]`.  
After including the `App\Test\Traits\AuthorizationTestTrait` to the test class,
the test function can replace this id attribute with
the actual id using the function `addUserRoleId($userAttr)` (first test example below).    

Or when two users are needed, the function 
`insertUserFixturesWithAttributes($authenticatedUserAttr, $otherUserAttr)`
can be used to insert the authenticated user and another user where the given user role id
is a `UserRole` Enum case (second test example below).  
This function also replaces the two user attribute arrays with the inserted user row data 
as the arguments are passed by reference. 
More info and an example can be found in the 
[`insertUserFixturesWithAttributes` documentation`](https://github.com/samuelgfeller/slim-example-project/wiki/Writing-Tests#function-insertuserfixtureswithattributes).

**Data provider**   

Data providers are an excellent way to provide the user roles of the authenticated user
and possibly other relevant users and data as well as the expected response data.

For some requests, changing or setting certain columns requires
a higher privilege than others. 
These variations should be tested with data providers. 

<details>
<summary><h3>Test Resource Creation Example With One User</h3></summary>

The requirements for each action are different, but in the following user creation example,
only the authenticated user needs to be created in advance.  
The user role of the new user that is created by the tested request is relevant for the
data provider cases.
Depending on this role, it requires a higher or lower privilege from the authenticated user.

**Authorization rules**
* Newcomer and advisor are not allowed to create any user
* Managing advisor is allowed to create user with role newcomer and advisor but not higher
* Admin is allowed to create user with role admin

**Data provider**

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
            // Advisor is the highest privilege not allowed to create user
            // Advisor - create newcomer - not allowed
            'advisor_create_newcomer' => [ 
                'authenticated_user' => $advisorAttr,
                'user_role_of_new_user' => UserRole::NEWCOMER,
                'expected_result' => $unauthorizedResult,
            ],
            // Managing advisor (lowest privilege allowed to create user)
            // Managing advisor - create user with role advisor (the highest allowed role) - allowed
            'managing_advisor_create_advisor' => [ 
                'authenticated_user' => $managingAdvisorAttr,
                'user_role_of_new_user' => UserRole::ADVISOR,
                'expected_result' => $authorizedResult,
            ],
            // Managing advisor - create user with role managing advisor (the lowest not allowed) - not allowed
            'managing_advisor_create_managing_advisor' => [ 
                'authenticated_user' => $managingAdvisorAttr,
                'user_role_of_new_user' => UserRole::MANAGING_ADVISOR,
                'expected_result' => $unauthorizedResult,
            ],
            // Admin - create user with role admin - allowed
            'admin_create_admin' =>[ 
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

As only the authenticated user needs to be created in advance, the test function can insert
the authenticated user with `insertFixturesWithAttributes()` and `addUserRoleId()`
to replace the user role enum case with the correct id.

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
        // Insert authenticated user and user linked to resource with given attributes containing the user role
        $authenticatedUserRow = $this->insertFixturesWithAttributes(
            new UserFixture(),
            $this->addUserRoleId($authenticatedUserAttr),
        );
        
        $userRoleFinderRepository = $this->container->get(UserRoleFinderRepository::class);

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

</details>

<details>
<summary><h3>Test Ressource Update Example</h3></summary>

To test the client update authorization cases, the authenticated user,
the user linked to the resource and the data to be changed are relevant because
they influence the expected result.

**Authorization rules**
* Newcomer is not allowed to change any client data
* Advisor is allowed to change client personal info data from any client
* Advisor isn't allowed to change client status if client is not assigned
to them (`user_id` in `client` table)
* Advisor is never allowed to assign a client to someone else
* Managing advisor is allowed to change all data of any client
* Only managing advisor and higher are allowed to undelete a client

**Data provider**  

The data provider contains the different cases with the expected result.

Foreign key values are not known in the data provider, so they are replaced with `'new'` and
replaced with the correct id in the test function.

File: `tests/Provider/Client/ClientUpdateProvider.php`

```php
<?php

namespace App\Test\Provider\Client;

use App\Domain\User\Enum\UserRole;
use Fig\Http\Message\StatusCodeInterface;

class ClientUpdateProvider
{

    public static function clientUpdateAuthorizationCases(): array
    {
        // Set different user role attributes
        $managingAdvisorAttr = ['user_role_id' => UserRole::MANAGING_ADVISOR];
        $advisorAttr = ['user_role_id' => UserRole::ADVISOR];
        $newcomerAttr = ['user_role_id' => UserRole::NEWCOMER];

        $personalInfoChanges = [
            'first_name' => 'NewFirstName',
            'last_name' => 'NewLastName',
            'birthdate' => '1999-10-22',
            'location' => 'NewLocation',
            'phone' => '011 111 11 11',
            'email' => 'new.email@test.ch',
            'sex' => 'O',
        ];

        $authorizedResult = [
            StatusCodeInterface::class => StatusCodeInterface::STATUS_OK,
            'db_changed' => true,
            'json_response' => [
                'status' => 'success',
                'data' => null, // age added in test function if present in request data
            ],
        ];
        $unauthorizedResult = [
            StatusCodeInterface::class => StatusCodeInterface::STATUS_FORBIDDEN,
            'db_changed' => false,
            'json_response' => [
                'status' => 'error',
                'message' => 'Not allowed to update client.',
            ],
        ];

        // To avoid testing each column separately for each user role, the most basic change is taken to test.
        // [foreign_key => 'new'] will be replaced in test function as user has to be added to the database first.
        return [
            // Newcomer
            // "owner" means from the perspective of the authenticated user
            'newcomer owner personal info' => [ // Newcomer owner - change first name - not allowed
                'user_linked_to_client' => $newcomerAttr,
                'authenticated_user' => $newcomerAttr,
                'data_to_be_changed' => ['first_name' => 'value'],
                'expected_result' => $unauthorizedResult,
            ],
            // Advisor
            'advisor owner client status' => [ // Advisor owner - change client status - allowed
                'user_linked_to_client' => $advisorAttr,
                'authenticated_user' => $advisorAttr,
                // client_status_id contains a temporary value replaced by the test function
                'data_to_be_changed' => array_merge(['client_status_id' => 'new'], $personalInfoChanges),
                'expected_result' => $authorizedResult,
            ],
            'advisor owner assigned user' => [ // Advisor owner - change assigned user - not allowed
                'user_linked_to_client' => $advisorAttr,
                'authenticated_user' => $advisorAttr,
                // user_id contains a temporary value replaced by the test function
                'data_to_be_changed' => ['user_id' => 'new'],
                'expected_result' => $unauthorizedResult,
            ],
            'advisor not owner personal info' => [ // Advisor not owner - change personal info - allowed
                'user_linked_to_client' => $managingAdvisorAttr,
                'authenticated_user' => $advisorAttr,
                'data_to_be_changed' => $personalInfoChanges,
                'expected_result' => $authorizedResult,
            ],
            'advisor not owner client status' => [ // Advisor not owner - change client status - not allowed
                'user_linked_to_client' => $managingAdvisorAttr,
                'authenticated_user' => $advisorAttr,
                'data_to_be_changed' => ['client_status_id' => 'new'],
                'expected_result' => $unauthorizedResult,
            ],
            'advisor owner undelete' => [ // Advisor owner - undelete client - not allowed
                'user_linked_to_client' => $newcomerAttr,
                'authenticated_user' => $advisorAttr,
                'data_to_be_changed' => ['deleted_at' => null],
                'expected_result' => $unauthorizedResult,
            ],
            // Managing advisor
            'managing advisor not owner all changes' => [ // Managing advisor not owner - change all data - allowed
                'user_linked_to_client' => $advisorAttr,
                'authenticated_user' => $managingAdvisorAttr,
                'data_to_be_changed' => array_merge(
                    $personalInfoChanges,
                    ['client_status_id' => 'new', 'user_id' => 'new']
                ),
                'expected_result' => $authorizedResult,
            ],
            'managing advisor not owner undelete' => [ // Managing advisor not owner - undelete client - allowed
                'user_linked_to_client' => $advisorAttr,
                'authenticated_user' => $managingAdvisorAttr,
                'data_to_be_changed' => ['deleted_at' => null],
                'expected_result' => $authorizedResult,
            ],
        ];
    }
    // ...
}
```

**Test function**  

The authenticated user and user linked to the client are inserted with the function
[`insertUserFixturesWithAttributes()`](https://github.com/samuelgfeller/slim-example-project/wiki/Writing-Tests#function-insertuserfixtureswithattributes) 
which also replaces the user attributes with the inserted user data.  

The `client_status_id` and `user_id` foreign key values are replaced with the correct id.

After the request is sent, the database and expected response data are asserted.

File: `tests/Integration/Client/ClientUpdateActionTest.php`

```php
class ClientUpdateActionTest extends TestCase
{
    use AppTestTrait;
    use HttpTestTrait;
    use HttpJsonTestTrait;
    use RouteTestTrait;
    use DatabaseTestTrait;
    use DatabaseExtensionTestTrait;
    use FixtureTestTrait;
    use AuthorizationTestTrait;

    /**
     * Test client update with different authenticated and assigned user roles.
     *
     * @dataProvider \App\Test\Provider\Client\ClientUpdateProvider::clientUpdateAuthorizationCases()
     *
     * @param array $userLinkedToClientRow client owner attributes containing the user_role_id
     * @param array $authenticatedUserRow authenticated user attributes containing the user_role_id
     * @param array $requestData data to be changed for the request body
     * @param array $expectedResult contains HTTP status code, bool if db_changed and json_response
     *
     * @return void
     */
    public function testClientSubmitUpdateActionAuthorization(
        array $userLinkedToClientRow,
        array $authenticatedUserRow,
        array $requestData,
        array $expectedResult
    ): void {
        // Insert authenticated user and user linked to resource with given attributes containing the user role
        $this->insertUserFixturesWithAttributes($authenticatedUserRow, $userLinkedToClientRow);

        // Insert client status
        $clientStatusId = $this->insertFixtureWithAttributes(new ClientStatusFixture())['id'];
        // Insert client that will be used for this test
        $clientAttributes = ['client_status_id' => $clientStatusId, 'user_id' => $userLinkedToClientRow['id']];
        // If deleted at is provided in the request data, it means that client should be undeleted
        if (array_key_exists('deleted_at', $requestData)) {
            // Add deleted at to client attributes
            $clientAttributes = array_merge($clientAttributes, ['deleted_at' => date('Y-m-d H:i:s')]);
        }
        $clientRow = $this->insertFixtureWithAttributes(new ClientFixture(), $clientAttributes,);

        // Insert other user and client status used for the modification request if needed.
        if (isset($requestData['user_id'])) {
            // Replace the value "new" from the data to be changed array with a new,
            // different user id (user linked previously + 1)
            $requestData['user_id'] = $clientRow['user_id'] + 1;
            $this->insertFixtureWithAttributes(new UserFixture(), ['id' => $requestData['user_id']]);
        }
        if (isset($requestData['client_status_id'])) {
            // Add previously not existing client status to request data (previous client status + 1)
            $requestData['client_status_id'] = $clientRow['client_status_id'] + 1;
            $this->insertFixtureWithAttributes(new ClientStatusFixture(), ['id' => $requestData['client_status_id']]);
        }

        // Simulate logged-in user by setting the user_id session variable
        $this->container->get(SessionInterface::class)->set('user_id', $authenticatedUserRow['id']);

        $request = $this->createJsonRequest(
            'PUT',
            $this->urlFor('client-update-submit', ['client_id' => $clientRow['id']]),
            $requestData
        );

        $response = $this->app->handle($request);

        // Assert status code
        self::assertSame($expectedResult[StatusCodeInterface::class], $response->getStatusCode());

        // Assert database
        if ($expectedResult['db_changed'] === true) {
            // HTML form element names are the same as the database columns, the same request array can be taken
            // to assert the db
            // Check that changes requested in the request body are reflected in the database
            $this->assertTableRowEquals($requestData, 'client', $clientRow['id']);
        } else {
            // If db is not expected to change, data should remain the same as when it was inserted from the fixture
            $this->assertTableRowEquals($clientRow, 'client', $clientRow['id']);
        }

        // If birthdate is in request body, age is returned in response data
        if (array_key_exists('birthdate', $requestData)) {
            $expectedResult['json_response']['data'] = [
                'age' => (new \DateTime())->diff(new \DateTime($requestData['birthdate']))->y,
            ];
        }

        $this->assertJsonData($expectedResult['json_response'], $response);
    }
    // ...
}
```
</details>

## Testing Emails
The [testing](https://github.com/samuelgfeller/slim-example-project/wiki/Mailing#testing)
section of the mailing chapter details how to test emails sent with the Symfony Mailer.

## Testing Logging
The section 
[asserting logged messages](https://github.com/samuelgfeller/slim-example-project/wiki/Logging#asserting-logged-messages)
contains a list of methods to assert logged messages with the Monolog TestHandler.