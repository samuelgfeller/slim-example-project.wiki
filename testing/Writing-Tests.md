This is a guide to write unit and integration tests with [PHPUnit](https://phpunit.de/)
and the helper traits [`selective/test-traits`](https://github.com/selective-php/test-traits).

```bash
composer require --dev phpunit/phpunit selective/test-traits
```

## Initialization

### Configuration

The `phpunit.xml` file in the root directory contains the configuration for PHPUnit.
See [here](https://github.com/samuelgfeller/slim-example-project/wiki/Testing#configuration).

### AppTestTrait

Before each test function, the application must be
[bootstrapped](https://github.com/samuelgfeller/slim-example-project/wiki/Webserver-config-and-bootstrapping#bootstrapping)
and the database cleared if required.
This is done with the `setUp()` function which is called automatically by PHPUnit before each
test function. The setup logic is the same for all tests, which means it can be extracted into a
trait. The same goes for the `tearDown()` function which is called after each test function.

The following `setUp()` function also sets the session to a memory session and inserts
the user roles into the database.

<details>
<summary>File: <code>tests/Traits/AppTestTrait.php</code></summary>

```php
<?php

namespace App\Test\Traits;

use App\Test\Fixture\UserRoleFixture;
use Cake\Database\Connection;
use DI\Container;
use Odan\Session\MemorySession;
use Odan\Session\SessionInterface;
use Psr\Container\ContainerInterface;
use Slim\App;
use UnexpectedValueException;

trait AppTestTrait
{
    protected ContainerInterface $container;
    
    protected App $app;

    protected function setUp(): void
    {
        // Start slim app
        $this->app = require __DIR__ . '/../../config/bootstrap.php';

        // Set $this->container to container instance
        $container = $this->app->getContainer();
        if ($container === null) {
            throw new UnexpectedValueException('Container must be initialized');
        }
        $this->container = $container;

        // Set memory sessions
        $this->container->set(SessionInterface::class, new MemorySession());

        // If setUp() is called in a testClass that uses DatabaseTestTrait, the method setUpDatabase() exists
        if (method_exists($this, 'setUpDatabase')) {
            // Check that database name from config contains the word "test"
            // This is a double security check to prevent unwanted use of dev db for testing
            if (!str_contains($container->get('settings')['db']['database'], 'test')) {
                throw new UnexpectedValueException('Test database name MUST contain the word "test"');
            }

            // Create tables
            $this->setUpDatabase($container->get('settings')['root_dir'] . '/resources/schema/schema.sql');

            if (method_exists($this, 'insertFixtures')) {
                // Automatically insert user roles
                $this->insertFixtures([UserRoleFixture::class]);
            }
        }
    }

    protected function tearDown(): void
    {
        if (method_exists($this, 'setUpDatabase')) {
            $connection = $this->container->get(Connection::class);
            $connection->rollback();
            $connection->getDriver()->disconnect();
            if ($this->container instanceof Container) {
                $this->container->set(Connection::class, null);
                $this->container->set(\PDO::class, null);
            }
        }
    }
}
```

</details>

In each test class, the `AppTestTrait` is included with the `use` keyword
at the top of the class.

```php
// ...

class ExampleTest extends TestCase
{
    use AppTestTrait;
    // ...
}
```

## Unit Tests

Unit tests are located in the `tests/Unit` directory.

To test individual units of code (e.g. functions, classes, modules) in isolation, the parts
around the tested unit are replaced by test doubles (mocks, stubs, etc.) with predefined
return values. They are fake objects that need to be configured to contain specific
methods and return values.   
Mocks, unlike stubs, can be programmed to expect specific method calls and parameters to
verify that the tested unit interacts with the mock as expected.

The `MockTestTrait.php` provides the `mock()` function which returns a mock object of the
given class and automatically adds it to the
[container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection#dependency-injection-container).  
Now instead of the real class, the mock object is injected and used by tested class.

The detailed documentation on how the stubs and mock can be created and configured can be found
[here](https://docs.phpunit.de/en/10.5/test-doubles.html).

Here is a list of some of the frequently used functions:

* `method($name)` - Sets the name of the mocked method
* `willReturn($value)` - Sets the return value of the mocked method
* `willReturnSelf()` - Sets the return value of the mocked method to the mock object itself
* `willReturnOnConsecutiveCalls($value1, $value2, ...)` - Sets the return value of the mocked method
  to the given values in the given order
* `with($value)` - Sets the expected parameter value of the mocked method
* `expects($count)` - Sets the expected number of times the mocked method is called. `$count`
  can be one of the following:
    * `never()` - The mocked method is expected to be called never
    * `once()` - The mocked method is expected to be called once
    * `exactly($count)` - The mocked method is expected to be called exactly (int) `$count` times

### Unit test example

Assuming `exampleFunction()` is the function to test in the `ExampleClass` class and
its logic is that it retrieves a string from the database with the PDO `query` function
and returns this string after transforming it to uppercase. The test could look like this:

File: `tests/Unit/ExampleClassTest.php`

```php
<?php

namespace App\Test\Unit;

use App\Test\Traits\AppTestTrait;
use Selective\TestTrait\Traits\MockTestTrait;
use PHPUnit\Framework\TestCase;

class ExampleClassTest extends TestCase
{
    use AppTestTrait;
    use MockTestTrait;

    public function testExample(): void
    {
        // Mock the PDO class and add it to the container
        $pdo = $this->mock(\PDO::class);

        // Configure the mock to return "hello world" when the query() function is called 
        // and expect the query() function to be called once
        $pdo->expects(self::once())
            ->method('query')
            ->willReturn('hello world');

        // Get the real instance of the class to test
        $exampleClass = $this->container->get(ExampleClass::class);

        // Call the function to test
        $result = $exampleClass->exampleFunction();

        // Assert that the result is the expected value
        $this->assertSame('HELLO WORLD', $result);
    }
}
```

## Integration Tests

The folder `tests/Integration` contains the integration test cases.

To test the overall behavior of the application, an HTTP request to a route is made with
a specific request method and request body. The response is then asserted to contain the
expected values.

Requests can be created with `HttpTestTrait.php` and `HttpJsonTestTrait.php`. They provide
the following functions:

* `createRequest()` - Creates a request object and accepts the parameters `$method`, `$uri` and `$serverParams`
* `createFormRequest()` - Creates a request object, adds the form data to the request body and sets
  the `Content-Type` header to `application/x-www-form-urlencoded`
* `createJsonRequest()` - Creates a request object, adds the JSON data to the request body and sets
  the `Content-Type` header to `application/json`

The functions above expect the `$uri` which is the full url of the route. To reference the routes
by their name, the `urlFor()` function in the `RouteTestTrait` can be used.

To make the request and get the response, `$this->app->handle()` is called with the request as argument.

```php
// ...

class TestActionTest extends TestCase
{
    use AppTestTrait;
    use HttpTestTrait;
    use RouteTestTrait;
    
    public function testAction(): void
    {
        $request = $this->createRequest('GET', $this->urlFor('routeName'))
        $response = $this->app->handle($request);
        // ...
    }
}
```

### Fixtures

### Database handling
