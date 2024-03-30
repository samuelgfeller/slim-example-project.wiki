* [Introduction](#introduction)
* [Installation](#installation)
* [Configuration](#configuration)
  * [Composer command](#composer-command)
* [Usage](#usage)

## Introduction
[PHPStan](https://phpstan.org/) is a static code analysis tool that helps find 
bugs in the code without running it. 

Among other things, PHPStan looks for:
* Type safety: Ensuring that the methods and functions are called with the correct number of parameters and the correct types.
* Unused code: Detecting unused variables, unused methods, unused properties, etc.
* Non-existent classes, methods, properties, or functions: Checking if the classes, methods, properties, or functions that are being called actually exist.
* Incorrect documentation: Verifying that PHPDoc comments match the actual types of the parameters and return values

## Installation
PHPStan can be installed as a development dependency using Composer:
```bash
composer require --dev phpstan/phpstan
```

## Configuration
The configuration of PHPStan is done in the `phpstan.neon` file in the root 
directory of the project. 
This file contains the paths to the directories that should be analyzed,
special rules and the [level of strictness](https://phpstan.org/user-guide/rule-levels) that
should be applied.

File `.phpstan.neon`
```neon
parameters:
    level: 8
    checkMissingIterableValueType: false
    paths:
        - src
        - tests
```

Please refer to the [PHPStan documentation](https://phpstan.org/user-guide/ignoring-errors) 
to learn how to ignore errors and suppress specific warnings.

### Composer command
To run PHPStan with a short command, add the following command to the `scripts` section of 
the `composer.json` file:

```json
"scripts": {
  "stan": "phpstan analyse -c phpstan.neon --no-progress --ansi",
}
```

## Usage
To run PHPStan, execute the following command in the terminal:
```bash
composer stan
```
