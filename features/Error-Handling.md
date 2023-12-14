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
messages:  errors, notices, and warnings. 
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
of the application. In development, it's useful to see the errors to debug the application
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
In production, no error detail should ever be made visible the user.   
File: `php.ini`
```ini
display_errors = Off
display_startup_errors = Off
error_reporting = E_ALL
log_errors = On
```

This will take into account the errors, log them and display a generic error page but not show the details.

# Custom error handler
The place where errors are logged, how they're logged and the form in which development error details 
and production error pages are displayed can be customized with a custom error handler.

Slim already has an own error handler used by default. It logs the errors and displays 
the details in a custom page.

In my opinion, the slim error handler can be improved in a few ways. Symfony has a [great
error page](https://symfony.com/doc/current/controller/error_pages.html) that displays the 
error details in a clear and pretty format.

The priority for me in an error details page is that the important and relevant bits are highlighted to be
seen clearly and recognized quickly. For example, the path to the file where the error occurred 
is less relevant than the file name and the line number. Or in the stack trace, the files located 
in the `vendor` directory are not as relevant as the ones in the `src` directory.

## Configuration
With a custom error handler, it is important to note that fatal errors that happen before
the error handler is initialized will be handled by the server default error handler. Errors
are logged in the default `error.log` and if and how they're displayed depends on the server configuration.   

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
### Environment specific values 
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
trace displayed to the client. 

This means that notices and warnings should be transformed into exceptions.

That way, the slim error middleware catches them, and the custom `DefaultErrorHandler` can display
the error details.

### Non fatal error handler middleware
This middleware is in charge of logging the non-fatal errors and throwing an `ErrorException`
if `display_error_details` is `true`.

The non-fatal errors have to be logged in this middleware, as in production, 
the `ErrorException` is not thrown for notices and warnings, which means that 
the `DefauleErrorHandler` will not be called and can't log these errors.

The `set_error_handler` function is the core of this middleware. It handles non-fatal
errors. 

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
                            $this->logger->warning(
                                "Warning [$severity] $message on line $line in file $file"
                            );
                        } // If error is non-fatal and is not a warning
                        else {
                            $this->logger->notice(
                                "Notice [$severity] $message on line $line in file $file"
                            );
                        }
                    }
                    // Throw ErrorException to have a stack trace and more error details for development
                    if ($this->displayErrorDetails === true) {
                        // Logging for fatal errors happens in DefaultErrorHandler.php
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

The middleware is added at the end of the middleware stack.

File: `config/middleware.php`
```php
use Slim\App;
use App\Application\Middleware\NonFatalErrorHandlerMiddleware;

return function (App $app) {

    // ...
    
    $app->add(NonFatalErrorHandlerMiddleware::class);
    // ErrorHandlerMiddleware is the only middleware that comes after the NonFatalErrorHandlerMiddleware
};
```

### Fatal error middleware

The `ErrorMiddleware` is in charge of catching fatal errors and
if there is an `Exception`, invoke the custom `DefaultErrorHandler.php`.   

Slim has an inbuilt `ErrorMiddleware` which is designed call an error handler.

In order for the `ErrorMiddleware` to know that it should use the custom error handler,
it has to be configured in the container with the `setDefaultErrorHandler` method.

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
section, that last middleware of the stack will actually be the first to be executed.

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

It is trivial that `ErrorMiddleware` is executed first because we want to cover the most errors possible
with the custom error handler. 
The `process` function of `ErrorMiddleware` only contains a `try` `catch` block and if this middleware
is the last in the stack, meaning the first called, it will catch every error that might happen in later
middlewares.   
**Everything that happens before the `process` function of `ErrorMiddleware` will not be caught 
and handled by the error handler set with slim**. This is also the case if there is faulty code in the 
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
or debugging tool. Errors are logged in the default `error.log` from the webserver the error 
displayed in the browser will either be the default PHP error message or the one from the debugging tool.



### How to get stacktrace and more infos from warnings
To get the details of an error that is not fatal, the [best way](https://stackoverflow.com/questions/6426758/php-log-stacktrace-for-warnings) 
is to transform it into an Exception. More specifically an ErrorException. [Docs about it](https://phptherightway.com/#ErrorException).  
This can be done in a function inside `set_error_handler()`. Example [here](https://www.php.net/manual/en/class.errorexception.php)    
It's important to note that unless caught, any Exception thrown will halt the script so even 
something harmless like `E_USER_NOTICE ` will do that.   
This was one of my concerns and at first I tried to create the error, pass it through my 
`ErrorHandler` and display the notice / warning at the end of the execution. (Explained 
[here](https://samuel-gfeller.atlassian.net/browse/SLE-57?focusedCommentId=10130). 
Contact me if interested.) As I was exasperating I discovered that big frameworks like 
Symfony and Laravel do exactly that in development, and I can just set `display_error_details` 
to `false` in production and not throw the error but still log them.   
One could even argue that it's preferable to develop this way and be exception-heavy like 
other languages e.g. Python. 


## Error Handler
Finally, the error handler, the core of all this.  
`__invoke` is called from `ErrorMiddleware` and exception along with config values are given as 
arguments.  
First of all, fatal errors are logged. For this we have to make sure that exception is not 
an instance of `ErrorException` because that would mean it's a warning / notice, and they
were already logged in the `ErrorHandlerMiddleware`.    

After that, the response body is created.   
If `$displayErrorDetails` is `false` the error message is made out of only the error code 
and the reason phrase (e.g. *500 Internal Error* or *404 Not found* ). This is then 
displayed in a nice user-friendly page.  
If `$displayErrorDetails` is `true` an HTML page is built with the exception details including
the stack trace. I like to have it displayed in a clear and pretty format, so I added a lot of
CSS. E.g. paths in the stack trace that don't contain the word `vender` are emphasised because
they are much more relevant to me. I also like to make a distinction from a warning / notice 
and I do that with the color red and orange. 

File: `src/Application/ErrorHandler/DefaultErrorHandler.php` (most up to date version can be
found [here](https://github.com/samuelgfeller/slim-example-project/blob/master/src/Application/ErrorHandler/DefaultErrorHandler.php))

```php
<?php

namespace App\Application\ErrorHandler;
use App\Domain\Validation\ValidationException;use Fig\Http\Message\StatusCodeInterface;use Psr\Http\Message\ResponseFactoryInterface;use Psr\Http\Message\ResponseInterface;use Psr\Http\Message\ServerRequestInterface;use Psr\Log\LoggerInterface;use Slim\Exception\HttpException;use Slim\Views\PhpRenderer;use Throwable;

readonly class DefaultErrorHandler
{

    public function __construct(
        private PhpRenderer $phpRenderer,
        private ResponseFactoryInterface $responseFactory,
        private LoggerInterface $logger,        
    ) {
    }

    /**
     * Invoke.
     *
     * @param ServerRequestInterface $request The request
     * @param Throwable $exception The exception
     * @param bool $displayErrorDetails Show error details
     * @param bool $logErrors Log errors
     *
     * @throws Throwable
     *
     * @return ResponseInterface The response
     */
    public function __invoke(
        ServerRequestInterface $request,
        Throwable $exception,
        bool $displayErrorDetails,
        bool $logErrors
    ): ResponseInterface {
        // Log error
        // ErrorException was configured to be thrown with set_error_handler which is for non-fatal errors
        // They are logged in ErrorHandlerMiddleware.php and not here because if displayErrorDetails is false
        // ErrorException is not thrown and they wouldn't be logged in prod
        if ($logErrors && !$exception instanceof \ErrorException) {
            // Error with no stack trace https://stackoverflow.com/a/2520056/9013718
            $this->logger->error(
                sprintf(
                    'Error: [%s] %s File %s:%s , Method: %s, Path: %s',
                    $exception->getCode(),
                    $exception->getMessage(),
                    $exception->getFile(),
                    $exception->getLine(),
                    $request->getMethod(),
                    $request->getUri()->getPath()
                )
            );
        }

        // Error output if script is called via cli (e.g. testing)
        if (PHP_SAPI === 'cli') {
            // If the column is not found and the request is coming from the command line, it probably means
            // that the database and code was changed and `composer migration:generate` and `composer schema:generate`
            // were not executed after the change.
            if ($exception instanceof \PDOException
                && str_contains($exception->getMessage(), 'Column not found')
            ) {
                echo "Column not existing. Try running `composer schema:generate` in the console and run tests again. \n";
            }
            // The exception is thrown to have the standard behaviour (important for testing)
            throw $exception;
        }

        // Detect status code
        $statusCode = $this->getHttpStatusCode($exception);
        $reasonPhrase = $this->responseFactory->createResponse()->withStatus($statusCode)->getReasonPhrase();

        // Depending on displayErrorDetails different error infos will be shared
        if ($displayErrorDetails === true) {
            $errorMessage = $this->getExceptionDetailsAsHtml($exception, $statusCode, $reasonPhrase);
            $errorTemplate = 'error/error-details.html.php'; // If this path fails, the default exception is shown
        } else {
            // If its a HttpException it's safe to show the error message to the user (used for custom )
            $exceptionMessage = $exception instanceof HttpException ? $exception->getMessage() : null;
            $errorMessage = [
                'exceptionMessage' => $exceptionMessage,
                'statusCode' => $statusCode,
                'reasonPhrase' => $reasonPhrase,
            ];
            $errorTemplate = 'error/error-page.html.php';
        }

        // Create response
        $response = $this->responseFactory->createResponse();

        // Render template
        $response = $this->phpRenderer->render(
            $response,
            $errorTemplate,
            ['errorMessage' => $errorMessage]
        );

        return $response->withStatus($statusCode);
    }

    /**
     * Get http status code.
     *
     * @param Throwable $exception The exception
     *
     * @return int The http code
     */
    private function getHttpStatusCode(Throwable $exception): int
    {
        // Detect status code
        $statusCode = StatusCodeInterface::STATUS_INTERNAL_SERVER_ERROR; // 500

        if ($exception instanceof HttpException) {
            $statusCode = (int)$exception->getCode();
        }

        if ($exception instanceof ValidationException) {
            $statusCode = StatusCodeInterface::STATUS_UNPROCESSABLE_ENTITY; // 422
        }

        $file = basename($exception->getFile());
        if ($file === 'CallableResolver.php') {
            $statusCode = StatusCodeInterface::STATUS_NOT_FOUND; // 404
        }

        return $statusCode;
    }

    /**
     * Build HTML with exception content and styling.
     *
     * @param Throwable $exception Error
     * @param int|null $statusCode
     * @param string|null $reasonPhrase
     *
     * @return string The full error message
     */
    private function getExceptionDetailsAsHtml(
        Throwable $exception,
        int $statusCode = null,
        string $reasonPhrase = null
    ): string {
        // Init variables
        $error = '<!DOCTYPE html><html><head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
        </head>';

        $file = $exception->getFile();
        $line = $exception->getLine();
        $message = $exception->getMessage();
        $trace = $exception->getTrace();

        // Check if it is a warning message or error
        $errorCssClass = $exception instanceof \ErrorException ? 'warning' : 'error';

        // prepare path to be more readable https://stackoverflow.com/a/9891884/9013718
        $lastBackslash = strrpos($file, '\\');
        $lastWord = substr($file, $lastBackslash + 1);
        $firstChunkFullPath = substr($file, 0, $lastBackslash + 1);
        // remove C:\xampp\htdocs\ and project name to keep only part starting with src\
        $firstChunkMinusFilesystem = str_replace('C:\xampp\htdocs\\', '', $firstChunkFullPath);
        // locate project name because it is right before the first backslash (after removing filesystem)
        $projectName = substr($firstChunkMinusFilesystem, 0, strpos($firstChunkMinusFilesystem, '\\') + 1);
        // remove project name from first chunk
        $firstChunk = str_replace($projectName, '', $firstChunkMinusFilesystem);

        // build error html page
        $error .= sprintf('<body class="%s">', $errorCssClass); // open body
        $error .= sprintf('<div id="title-div" class="%s">', $errorCssClass); // opened title div
        if ($statusCode !== null && $reasonPhrase !== null) {
            $error .= sprintf(
                '<p><span>%s | %s</span><span id="exception-name">%s</span></p>',
                $statusCode,
                $reasonPhrase,
                get_class($exception)
            );
        }
        $error .= sprintf(
            '<h1>%s in <span id="first-path-chunk">%s </span>%s on line %s.</h1></div>', // closed title div
            $message,
            $firstChunk,
            $lastWord,
            $line
        );

        $error .= sprintf('<div id="trace-div" class="%s"><table>', $errorCssClass); // opened trace div / opened table
        $error .= '<tr class="non-vendor"><th id="num-th">#</th><th>Function</th><th>Location</th></tr>';
        foreach ($trace as $key => $t) {
            // Sometimes class, type, file and line not set e.g. pdfRenderer when var undefined in template
            $t['class'] = $t['class'] ?? '';
            $t['type'] = $t['type'] ?? '';
            $t['file'] = $t['file'] ?? '';
            $t['line'] = $t['line'] ?? '';
            // remove everything from file path before the last \
            $fileWithoutPath = $this->removeEverythingBeforeChar($t['file']);
            // remove everything from class before last \
            $classWithoutPath = $this->removeEverythingBeforeChar($t['class']);
            // if file path contains "vendor", a css class is added to highlight it
            $nonVendorFileClass = !str_contains($t['file'], 'vendor') ? 'non-vendor' : '';
            // if file and class path don't contain vendor, add "non-vendor" class to add highlight on class
            $classIsVendor = str_contains($t['class'], 'vendor');
            $nonVendorClassClass = !empty($nonVendorFileClass) && !$classIsVendor ? 'non-vendor' : '';
            // Get function arguments
            $args = [];
            foreach ($t['args'] as $argument) {
                $args[] = $this->getTraceArgumentAsString($argument);
            }
            $args = implode(', ', $args);
            // adding html
            $error .= sprintf(
                '<tr><td class="%s">%s</td><td class="function-td %s">%s</td><td class="%s">%s</td></tr>',
                $nonVendorFileClass,
                $key,
                $nonVendorClassClass,
                $classWithoutPath . $t['type'] . $t['function'] . "(<i style='color: #395186'>$args</i>)",
                // only last 85 chars
                $nonVendorFileClass,
                $fileWithoutPath . ':<span class="lineSpan">' . $t['line'] . '</span>',
            );
        }
        $error .= '</table></div>'; // close table
        $error .= '<style>
            @import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400&display=swap");
            * { white-space: break-spaces; overflow-wrap: anywhere; }
            body { margin: 0; background: #ffd9d0; font-family: "Poppins", Geneva, AppleGothic, sans-serif; }
            body.warning { background: #ffead0; }
            body.error { background: #ffd9d0; }
            #title-div{ padding: 5px 10%; color: black; margin:30px; background: tomato; border-radius: 0 35px; box-shadow: 0 0 17px tomato; }
            #title-div h1 { margin-top: 4px; }
            #title-div.warning { background: orange; box-shadow: 0 0 17px orange;}
            #title-div.error { background: tomato; box-shadow: 0 0 17px tomato;}
            #first-path-chunk{ font-size: 0.7em; }
            #trace-div{ width: 80%; margin: auto auto 40px; min-width: 350px; padding: 20px; background: #ff9e88; border-radius: 0 35px;
                 box-shadow: 0 0 10px #ff856e; }
            #trace-div.warning { background: #ffc588; box-shadow: 0 0 10px #ffad6e; }
            #trace-div.error { background: #ff9e88; box-shadow: 0 0 10px #ff856e; }
            #trace-div h2{ margin-top: 0; padding-top: 19px; text-align: center; }
            #trace-div table{ border-collapse: collapse;   width: 100%; overflow-x: auto; }
            #trace-div table td, #trace-div table th{  /*border-top: 6px solid red;*/ padding: 8px; text-align: left;}
            #trace-div table tr td:nth-child(3) { min-width: 100px; }
            #num-th { font-size: 2em; color: #a46856; margin-right: 50px;}
            .non-vendor{ font-weight: bold; font-size: 1.2em;} 
            .non-vendor .lineSpan{ font-weight: bold; color: #b00000;font-size: 1.3em; } 
            .is-vendor{ font-weight: normal;} 
            #exception-name { float: right}
            /* When screen smaller than 1000px */
            @media screen and (max-width: 1000px) {
                #trace-div { font-size: 0.8em; }
                #title-div h1 { font-size: 1.6em; }
            }
            /* When screen smaller than 810px */
            @media screen and (max-width: 810px) {
                #trace-div table { font-size: 1.1em; }
                #title-div {box-sizing: border-box; margin-left: 0; margin-right: 0; width: 100%; }
            }
            /* When screen bigger than 810px */
            @media screen and (min-width: 810px) {
                #trace-div table tr td:first-child, #trace-div table tr th:first-child { padding-left: 20px; }
            }
            
            </style>';
        $error .= '</body></html>'; // close body

        return $error;
    }

    private function removeEverythingBeforeChar(string $string, string $lastChar = '\\'): string
    {
        return trim(substr($string, strrpos($string, $lastChar) + 1));

        // alternative https://coderwall.com/p/cpxxxw/php-get-class-name-without-namespace
        //        $path = explode('\\', __CLASS__);
        //        return array_pop($path);
    }

    /**
     * The stack trace contains called functions with function arguments
     * that can be of any type (objects, arrays, strings or null).
     * This function returns such an argument as string.
     *
     * @param mixed $argument
     *
     * @return string
     */
    private function getTraceArgumentAsString(mixed $argument): string
    {
        if ($argument === null) {
            $formatted = 'NULL';
        } elseif (is_string($argument)) {
            if (strlen($argument) > 15) {
                $argument = substr($argument, 0, 15) . '...';
            }
            $formatted = '"' . $argument . '"';
        } elseif (is_object($argument)) {
            $formatted = get_class($argument);
            $nonVendor = str_starts_with($formatted, 'App');
            // Only keep last part of class string
            if (strlen($formatted) > 15) {
                $formatted = trim(substr($formatted, strrpos($formatted, '\\') + 1));
            }
            $formatted = $nonVendor ? "<b>Object($formatted)</b>" : "Object($formatted)";
        } elseif (is_array($argument)) {
            // Convert each array element to string recursively
            $elements = array_map(function ($element) {
                return $this->getTraceArgumentAsString($element);
            }, $argument);

            return '[' . implode(', ', $elements) . ']';
        } else {
            $formatted = (string)$argument;
        }

        return $formatted;
    }
}
```

The template is basically just including the default layout and outputting the `$errorMessage`
which is in HTML.   
File: `errpr-detail.html.php`
```php
<?php
/**
 * @var array $errorMessage containing html error page
 */

echo $errorMessage;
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
