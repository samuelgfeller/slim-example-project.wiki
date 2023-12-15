The excellent chapter [Errors and Exceptions](https://phptherightway.com/#errors_and_exceptions) from 
PHP The Right Way explains in great detail how PHP handles errors.   

PHP is an "exception-light" programming language meaning that it doesn't throw exceptions
for every little thing that goes wrong unlike other languages such as Python.

The following will not throw an exception but a warning 
`Warning: Undefined variable $foo` and `Hey` will still be printed.
```php
<?php
echo $foo;
echo 'Hey';
```

PHP categorizes errors into different levels of severity, with three primary types of 
messages: errors, notices, and warnings. 
Each type corresponds to a specific constant, namely `E_ERROR`, `E_NOTICE`, and `E_WARNING`.  
The list of all error constants can be found [here](https://www.php.net/manual/en/errorfunc.constants.php).

### Fatal Errors 
Errors with the severity `E_ERROR` are fatal and result in the termination of the script execution.
They occur when there is a critical error, for e.g. a syntax error or undefined function.

### Warnings and Notices   
Notices (`E_NOTICE`) and warnings (`E_WARNING`) don't halt the script execution. 
They produce a message and continue processing.

Notices are advisory messages that occur when PHP encounters something that might be an error,
and warnings are non-fatal errors.

## Error reporting
Displaying error details to the user exposes information about the structure
of the application. In development, it's useful to see the errors to debug the application, 
but in production, it would present a security risk should thus be disabled.

By default, errors are logged in the webserver `error.log` file.

Here is a summary of the error configuration options:
* [error_reporting](https://www.php.net/manual/en/errorfunc.configuration.php#ini.error-reporting): 
What levels of errors get triggered.
* [display_errors](https://www.php.net/manual/en/errorfunc.configuration.php#ini.display-errors): 
Whether to show triggered errors in script output.
* [display_startup_errors](https://www.php.net/manual/en/errorfunc.configuration.php#ini.display-startup-errors): 
Whether to show triggered errors during PHP's startup sequence.
* [log_errors](https://www.php.net/manual/en/errorfunc.configuration.php#ini.log-errors): 
Whether to write triggered errors to a log file.

If `error_reporting` should always be set to `E_ALL` except if certain errors should be completely
ignored.

### Development settings
To show every possible error during development, the `php.ini` file should be configured like this:

```ini
display_errors = On
display_startup_errors = On
error_reporting = E_ALL
log_errors = On
```

This will show the error details to the user either by the default PHP error message, 
the framework default error handler, the debugging tool 
(an xdebug error looks like [this](https://i.stack.imgur.com/v2IPn.png)) or
a custom error handler.

### Production settings
In production, no error detail should ever be made visible to the user.   
File: `php.ini`
```ini
display_errors = Off
display_startup_errors = Off
error_reporting = E_ALL
log_errors = On
```

This will take into account the errors, log them and display a generic error page but not show the details.

# Custom error handler
The place where errors are logged, how they're logged, and the form in which development error details 
and production error pages are displayed can be customized with a custom error handler.

Slim already has an own error handler used by default. It logs the errors and displays 
the details in a page designed by the framework.

In my opinion, the slim error handler can be improved in a few ways. Symfony has a [great
error page](https://symfony.com/doc/current/controller/error_pages.html) that displays the 
error details in a clear and pretty format.

The priority for me in an error details page is that the important and relevant bits are highlighted to be
seen clearly and recognized quickly. For example, the path to the file where the error occurred 
doesn't need to have the same font-size as the file name and the line number. And the part before
`src/` can be completely removed.
Or in the stack trace, the files located `src` directory should stand out next to those
in the `vendor` directory. 

## Configuration
With a custom error handler, it is important to note that errors that happen before
the error handler is initialized will be handled 
by the server default error handler. 
Errors are logged in the default `error.log` and if and how they're displayed depends on the server 
configuration.   

This is why it is important to configure the `php.ini` file correctly even if the
custom error handler is configured separately. 

### Default values
The custom error handler uses the following configuration values.  
They are initialized in `defaults.php` and should be changed in the environment specific config files.    

File: `config/defaults.php` 
```php
// Error handler
$settings['error'] = [
    // Should be set to false in production. When set to true, it will throw an ErrorException for notices and warnings.
    'display_error_details' => false,
    // Should be set to false for unit tests
    'log_errors' => true,
    // Log error details
    'log_error_details' => true,
];
```
### Environment specific configuration 
See [here](https://github.com/samuelgfeller/slim-example-project/wiki/Configuration#setting-the-right-environment)
how the different environments are set.

#### Development
While developing errors, warnings and notices should be displayed in the browser. 

File: `config/env/env.dev.php`   
```php
// Display error details in browser and throw ErrorException for notices and warnings
$settings['error']['display_error_details'] = true;
```
#### Production
In production errors, warnings and notices should be logged but details shouldn't be shown to the client.  

File: `config/env/env.prod.php` 
```php
// Display generic error page without details
$settings['error']['display_error_details'] = false;
```
#### Testing
During testing, every notice and warning should bring the test to a halt, so 
`display_error_details` should be `true`.

File: `config/env/env.test.php` 
```php
// Enable display_error_details for testing as this will throw an ErrorException for notices and warnings
$settings['error']['display_error_details'] = true;
```

## Error Middlewares
During development, notices and warnings should be addressed the same way as fatal errors.
The script should stop the execution, the error logged and an error details page with stack
trace displayed in the browser.  
Symfony and Laravel do it for a long time in debug mode.

This means that notices and warnings must be transformed into exceptions.

That way, the slim `ErrorMiddleware` catches them, and the custom `DefaultErrorHandler` can display
the error details.

### Non fatal error handler middleware
The `NonFatalErrorHandlerMiddleware` is in charge of logging the non-fatal errors and throwing 
an `ErrorException` if `display_error_details` is `true` which turns them into fatal errors in development.

These notices and warnings have to be logged in this middleware, as in production, 
the `ErrorException` is not thrown for notices and warnings 
(because `display_error_details` is `false`), which means that 
the `DefaultErrorHandler` will not be called and can't log these errors. 

The PHP `set_error_handler` function in this middleware allows the handling the non-fatal errors. 

File: `src/Application/Middleware/NonFatalErrorHandlerMiddleware.php`
```php
<?php

namespace App\Application\Middleware;

use ErrorException;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Psr\Log\LoggerInterface;

final class NonFatalErrorHandlerMiddleware implements MiddlewareInterface
{
    private bool $displayErrorDetails;
    private bool $logErrors;

    public function __construct(bool $displayErrorDetails, bool $logErrors, private readonly LoggerInterface $logger)
    {
        $this->displayErrorDetails = $displayErrorDetails;
        $this->logErrors = $logErrors;
    }

    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        // set_error_handler only handles non-fatal errors, this function is not called by fatal errors.
        set_error_handler(
            function ($severity, $message, $file, $line) {
                // Don't throw exception if error reporting is turned off.
                // '&' checks if a particular error level is included in the result of error_reporting().
                if (error_reporting() & $severity) {
                    // Log all non fatal errors
                    if ($this->logErrors) {
                        // If error is warning
                        if ($severity === E_WARNING | E_CORE_WARNING | E_COMPILE_WARNING | E_USER_WARNING) {
                            $this->logger->warning("Warning [$severity] $message on line $line in file $file");
                        } // If error is non-fatal and is not a warning
                        else {
                            $this->logger->notice("Notice [$severity] $message on line $line in file $file");
                        }
                    }
                    // Throw ErrorException to have a stack trace and more error details for development
                    if ($this->displayErrorDetails === true) {
                        throw new ErrorException($message, 0, $severity, $file, $line);
                    }
                }
                return true;
            }
        );
        return $handler->handle($request);
    }
}
```

The `NonFatalErrorHandlerMiddleware` is instantiated in the 
[DI-container](https://github.com/samuelgfeller/slim-example-project/wiki/Dependency-Injection#dependency-injection-container)
with the `display_error_details` and `log_errors` config values as well as the logger instance.

File: `config/container.php` 
```php
use App\Application\Middleware\NonFatalErrorHandlerMiddleware;
use Psr\Container\ContainerInterface;
use Psr\Log\LoggerInterface;

return [

    // ...

    NonFatalErrorHandlerMiddleware::class => function (ContainerInterface $container) {
        $config = $container->get('settings')['error'];
        $logger = $container->get(LoggerInterface::class);
        return new NonFatalErrorHandlerMiddleware(
            (bool)$config['display_error_details'],
            (bool)$config['log_errors'],
            $logger,
        );
    },
];
```

This middleware is the second last in the middleware stack.

File: `config/middleware.php`
```php
use Slim\App;
use App\Application\Middleware\NonFatalErrorHandlerMiddleware;

return function (App $app) {

    // ...
    
    $app->add(NonFatalErrorHandlerMiddleware::class);
    // ErrorMiddleware is the only middleware that comes after the NonFatalErrorHandlerMiddleware
};
```

### Fatal error middleware

The `ErrorMiddleware` is in charge of catching fatal errors and
if there is an `Throwable`, invoke the custom `DefaultErrorHandler.php`.   

Slim has an inbuilt `ErrorMiddleware` which is designed call an error handler.

In order for the `ErrorMiddleware` to know that it should use the custom error handler,
it has to be configured in the container with the `setDefaultErrorHandler` method.

The `ErrorMiddleware` is instantiated with the config values and logger.

File: `config/container.php`
```php
use App\Application\Handler\DefaultErrorHandler;
use App\Application\Middleware\ErrorHandlerMiddleware;
use Psr\Container\ContainerInterface;
use Slim\Middleware\ErrorMiddleware;
use Psr\Log\LoggerInterface;
use Slim\App;

return [

    // ...
    
    // Set error handler to custom DefaultErrorHandler
    ErrorMiddleware::class => function (ContainerInterface $container) {
        $config = $container->get('settings')['error'];
        $app = $container->get(App::class);

        $logger = $container->get(LoggerInterface::class);

        $errorMiddleware = new ErrorMiddleware(
            $app->getCallableResolver(),
            $app->getResponseFactory(),
            (bool)$config['display_error_details'],
            (bool)$config['log_errors'],
            (bool)$config['log_error_details'],
            $logger
        );

        // Set the custom error handler
        $errorMiddleware->setDefaultErrorHandler(
            $container->get(\App\Application\ErrorHandler\DefaultErrorHandler::class)
        );

        return $errorMiddleware;
    },
];
```

The `ErrorMiddleware` is added at the end of the middleware stack. 
It is important that it is the last middleware because, as explained in the
[Routing and Middleware](https://github.com/samuelgfeller/slim-example-project/wiki/Routing-and-middleware#order-of-execution)
section, that last middleware of the stack will be the first to be executed.

File: `config/middleware.php`
```php
use Slim\App;
use App\Application\Middleware\ErrorHandlerMiddleware;
use Slim\Middleware\ErrorMiddleware;

return function (App $app) {

    // ...

    $app->add(NonFatalErrorHandlerMiddleware::class); 
    $app->add(ErrorMiddleware::class);
};
```

It is essential that `ErrorMiddleware` is executed first because the goal is to cover as many errors as possible
with the custom error handler. 
The `process` function of `ErrorMiddleware` contains a `try` `catch` block and if this middleware
is the last in the stack, meaning the first called, it will catch every error that might happen later.   
**Everything that happens before the `process` function of `ErrorMiddleware` will not be caught 
and handled by the error handler set with slim**. This is also not the case if there is faulty code in the 
error handler itself.

File: `vendor/slim/slim/Slim/Middleware/ErrorMiddleware.php`
```php
public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
{
    try {
        return $handler->handle($request);
    } catch (Throwable $exception) {
        return $this->handleException($request, $exception);
    }
}
```

If, for instance, an error occurs during 
[bootstrapping](https://github.com/samuelgfeller/slim-example-project/wiki/Webserver-config-and-bootstrapping#bootstrapping), 
it falls back to the default error handler from the webserver
or debugging tool.   
Errors are logged in the default `error.log` from the webserver and the error 
displayed in the browser will either be the default PHP error message or rendered by the debugging tool.

## Custom Error Handler
The custom error handler is in charge of logging the errors and displaying the error details page.

It was instantiated and then added to the `ErrorMiddleware` in the container 
configuration via the `setDefaultErrorHandler` method.  
It's called when a `Throwable` is caught in the `ErrorMiddleware`.

The error handler instance is called like a function in `ErrorMiddleware` with the required arguments 
so the `__invoke` [magic method](https://www.php.net/manual/en/language.oop5.magic.php#object.invoke)
is implemented.

### 
The first thing the `DefaultErrorHandler` does is log the error except if the exception is an
instance of `ErrorException` because that would mean it's a warning / notice, and they
were already logged in the `NonFatalErrorHandlerMiddleware`.

Then, it checks if the script is called via the command line. 
If that is the case, the script was probably run by the testing framework  
which has its [own error handler](https://docs.phpunit.de/en/10.5/error-handling.html) 
that is more suitable for the console as it supports syntax highlighting and 
a stack trace with hyperlinks. 
Therefore, the exception that was caught is thrown so that the PHPUnit error handler can 
handle it.
The logger is probably disabled in the testing configuration, so the error is not logged.

[//]: # (If the script is not called via the command line, the error should be displayed in the browser.)

After that, the response is created and rendered.

There are two ways the error can be displayed. 
Either with the error details in dev mode or a generic error page that keeps things vague.

This is determined by the `display_error_details` config value passed as an argument 
to the `__invoke` method.

If `$displayErrorDetails` is `false`, a generic error page is rendered with the status code 
and the reason phrase (e.g. *500 Internal Error* or *404 Not found* ). 
If the exception is an instance of `HttpException`, the message of the exception is also displayed.

If `$displayErrorDetails` is `true`, the `DefaultErrorHandler` builds 
HTML page is built with the exception details including
the stack trace. I like to have it displayed in a clear and pretty format, so I added a lot of
CSS. E.g. paths in the stack trace that don't contain the word `vender` are emphasised because
they are much more relevant to me. I also like to make a distinction from a warning / notice 
and I do that with the color red and orange. 

File: `src/Application/ErrorHandler/DefaultErrorHandler.php` (most up to date version can be
found [here](https://github.com/samuelgfeller/slim-example-project/blob/master/src/Application/ErrorHandler/DefaultErrorHandler.php))

```php
```

For the user-friendly error-page a little more styling is added.   
File: `error-page.html.php` code can be found [here](https://github.com/samuelgfeller/documentation/blob/master/html-css/pages/user-friendly-error-page.md).


## Conclusion
This makes debugging a lot more fun for me since the error is displayed in a clear and pretty
format, exactly like I want it to.
  
It's not perfect however and if something breaks inside one of the code blocks that were shown 
above, the default handler will be called and the error will be logged at the default place.
It's important to be aware of this.

![Error page](https://i.imgur.com/YNfd6Ab.png) 
