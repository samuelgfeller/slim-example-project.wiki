Automated testing is a huge help when developing or maintaining software because
it allows us to catch bugs early and greatly increase the confidence that the application
works as intended after doing changes in the code.

The code is tested with test cases that execute a function or action and then compare the
actual result with the expected result.

Two main types of functional white-box software testing are unit and integration tests.

## Unit and Integration Testing

### Unit Tests

Unit tests focus on testing individual units of code in isolation, such as functions, classes,
or modules.  
The goal is to ensure that each unit operates as expected and produces the correct
results independently of other parts of the software.

### Integration Tests

Integration tests focus on testing how different units or modules of code work
together as a cohesive system.   
The interaction between components is evaluated
to ensure that they communicate and function correctly as a whole.

Integration tests involve simulating user interactions by creating HTTP requests
that traverse all the
[layers](https://github.com/samuelgfeller/slim-example-project/wiki/Architecture)
of the backend, communicate with the database and other adapters, and return a response.

That way, the overall behavior of the application can be tested efficiently and easily.

### Unit Tests vs. Integration Tests

For unit testing, only the unit under test is tested in isolation, which means that
all dependencies surrounding this unit must be replaced by test doubles (mocks, stubs, etc.)
with predefined return values.  
This takes time and effort to set up and maintain.  
If a dependency changes, for example, a function name, a parameter, or a return value type,
the test double has to be updated as well in the test case.

Unit tests are very precise but also not flexible and are tightly coupled to the implementation.  
This makes sense in some cases, for e.g. when developing a library or when a complex critical
function needs to be tested thoroughly to ensure it works as expected.  
But in a lot of cases in real-world web applications, it's not worth the effort to test
every single component individually when they can be tested together with few lines of code
with integration tests.

It can even be counterproductive.
If the code is refactored, the unit tests have to
be refactored as well, which not only increases the workload but also makes them not a
good indicator if the application still works like before.

Ideally, a test should be green before and after the refactoring.   
This is when writing tests actually makes sense and worth the extra effort.   
They make sure that the application works as intended, are relatively easy to write
and robust to changes in the code, meaning they don't have to be re-written all the time.

## Test Environment

The tests are written with the [PHPUnit](https://phpunit.de/) testing framework which
can be added to the project as a development dependency with [Composer](https://getcomposer.org/).

```bash
composer require --dev phpunit/phpunit
```

The tests are located in the `tests` directory with the following structure:

```
├── Tests
    ├── Integration          # integration tests
    ├── Unit                 # unit tests
    ├── Fixture              # database content to be added as preparation in test db for integration tests
    ├── Provider             # data provider to run the same test cases with different data
    └── Traits               # utility traits (test setup, database connection, helpers)
```

### Configuration
The `phpunit.xml` file in the root directory contains the configuration for PHPUnit.
It defines the directories where the tests are located and the directories that are excluded.  
It also sets the `APP_ENV` environment variable to `test` so that the application loads the
test configuration from `config/env.test.php`.

File: `phpunit.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" colors="true" backupGlobals="false"
         xsi:noNamespaceSchemaLocation="https://schema.phpunit.de/10.1/phpunit.xsd" cacheDirectory=".phpunit.cache"
         backupStaticProperties="false">
    <coverage/>
    <testsuites>
        <testsuite name="Integration">
            <directory suffix="Test.php">tests/Integration</directory>
        </testsuite>
        <testsuite name="Unit">
            <directory suffix="Test.php">tests/Unit</directory>
        </testsuite>
    </testsuites>
    <php>
        <!--    APP_ENV has to be "test" for env.test.php (test config values) to load  -->
        <env name="APP_ENV" value="test"/>
        <env name="PHPUNIT_TEST_SUITE" value="1"/>
    </php>
    <source>
        <include>
            <directory suffix=".php">src</directory>
        </include>
        <exclude>
            <directory>bin</directory>
            <directory>build</directory>
            <directory>docs</directory>
            <directory>public</directory>
            <directory>tmp</directory>
            <directory>vendor</directory>
        </exclude>
    </source>
</phpunit>
```

### Test Setup with Traits

Traits are a way to reuse code easily in multiple classes.
With the `use` keyword, they can be included in a class and all their methods
are available in that class like they'd be part of the class itself.  
They are ideal for functions that are used in multiple test cases.

#### Setup and Teardown

Test cases are classes that extend the `TestCase` class from PHPUnit.
They contain the test methods that are executed when running the tests.
Before each test method is run, the `setUp` method is automatically executed (if it exists)
and the `tearDown` method is executed after each test method.

This is practical for setting up the test environment and cleaning up after the test is done.
Since every test method has the same setup and teardown logic, these functions can
be extracted into a trait.

The `AppTestTrait` contains the `setUp` method which bootstraps the application, makes
the [container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection#dependency-injection-container)
available, sets up the database connection and creates a fresh test database schema.  
The `tearDown` function in this trait disconnects from the database.

#### Helper Traits

The traits are located in the `tests/Traits` directory.

This project also works closely with the collection of traits
[selective/test-traits](https://github.com/selective-php/test-traits)
which contains a lot of useful traits to interact with the database, make HTTP requests,
assert emails, mock classes, and more.

### Data Providers

To test a use-case under different conditions, the same test logic can be run with different data.
Each run comes with a different set of data and possibly a different expected result.

[Data providers](https://phpunit.readthedocs.io/en/9.5/writing-tests-for-phpunit.html#data-providers)
are static functions in a "Provider" class that return an array of arrays with the different data that
should be used for the different iterations of the test function.

The `@dataProvider` annotation can be used to specify the function that will
provide the data in the parameters of the test function.

File: `tests/Provider/Example/ExampleProvider.php`

```php
<?php

namespace App\Test\Provider\Example;

class ExampleProvider
{
    public static function provideExampleData(): array
    {
        return [
            [0, 1],
            // The data sets can be named with string keys for a more verbose output as
            // it will contain that name of a dataset that breaks a test.
            'one' => [1, 2],
            // The array values can also have string keys, but the order is what matters and will 
            // correspond to the order of parameters in the test function.
            'two' => ['input' => 2, 'expected' => 3],
        ];
    }
}
```

File: `tests/Integration/Example/ExampleTest.php`

```php
<?php

namespace App\Test\Integration\Example;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
    /**
     * @dataProvider \App\Test\Provider\Example\ExampleProvider::provideExampleData
     */
    public function testExample(int $input, int $expected): void
    {
        $this->assertSame($expected, $input + 1);
    }
}
```





