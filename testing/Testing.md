
Automated testing is essential when developing and maintaining software because
it allows catching bugs early and greatly increase the confidence that the application
works as intended after doing changes in the code.

The code is tested with test cases that execute a function or action and then compare the
actual result with the expected result.

Two main types of functional white-box software testing are unit and integration tests.

## Unit and Integration Testing

### Unit tests

Unit tests focus on testing individual units of code in isolation, such as functions, classes,
or modules.  
The goal is to ensure that each unit operates as expected and produces the correct
results independently of other parts of the software.

### Integration tests

Integration tests focus on testing how different units or modules of code work
together as a cohesive system.   
The interaction between components is evaluated
to ensure that they communicate and function correctly as a whole.

Integration tests involve simulating user interactions by creating HTTP requests
that traverse all the
[layers](https://github.com/samuelgfeller/slim-example-project/wiki/Architecture)
of the backend, communicate with the database and other adapters, and return a response.

That way, the overall behavior of the application can be tested efficiently and easily.

### Unit vs. Integration tests

For unit tests, all dependencies surrounding this unit must be replaced by test doubles (mocks, stubs, etc.)
with predefined return values.  
This takes time and effort to set up and maintain.  
If a dependency changes, for example, a function name, a parameter, or a return value type,
the test double has to be updated in each case.

Unit tests are very precise but not flexible, and they're tightly coupled to the implementation.  
This makes sense in some cases, for e.g. when developing a library or when a complex critical
function needs to be tested thoroughly to ensure it works as expected.  
But in a lot of cases in real-world web applications, it's not worth the effort to test
every single component individually when they can be tested together with few lines of code
with integration tests.

It can even be counterproductive.
If the code is refactored, the unit tests have to
be refactored as well, which not only increases the workload but also makes them not a
good indicator if the application still works like before.

Ideally, a test should be green before and after refactoring.   
This is when writing tests actually makes sense and is worth the extra effort.   
The tests make sure that the application works as intended, they're relatively easy to write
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
It defines the directories that contain tests, the ones that are excluded, 
and the test class suffix.
The `APP_ENV` environment variable is set to `test`. 
This tells the application to use the test settings from the `config/env.test.php` file.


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



### Test setup with Traits

Traits are a way to reuse code easily in multiple classes.
With the `use` keyword, they can be included in a class and all their methods
are available in that class as if they'd be part of the class itself.  
They are ideal for functions that are used in multiple test cases.

#### Setup and Teardown

Test cases are classes that extend the `TestCase` class from PHPUnit.
They contain the test methods that are executed when running the tests.
Before each test method is run, the `setUp` method is automatically executed (if it exists)
and the `tearDown` method is executed after each test method.

This is practical for setting up the test environment and cleaning up after the test is done.
Since every test method has the same setup and teardown logic, these functions are
extracted into a trait.

The `AppTestTrait` contains the `setUp` method which bootstraps the application, makes
the [container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection#dependency-injection-container)
available, sets up the database connection and creates a fresh test database schema.

The `tearDown` function disconnects the database.

#### Helper Traits

The traits are located in the `tests/Traits` directory.

This project also works closely with the collection of traits
[selective/test-traits](https://github.com/selective-php/test-traits)
which contains a lot of useful traits to interact with the database, make HTTP requests,
assert emails, mock classes, and more.

```bash
composer require --dev selective/test-traits
```




