To make the application accessible to people who speak different languages, translation
is an important feature.

PHP natively supports localization system **gettext** which is great because there is no need
for an external library. 
It is also rapid and efficient.

### How it works
All translatable strings are wrapped in a function called `__()` which is an 
alias for `gettext()`.

The translation to the available languages are in `.po` and `.mo` files 
stored in the project.

The PHP function `setlocale` tells gettext which language it should use.

Now, whenever the function `__()` is used, gettext will automatically take 
the correct translation based on the locale.

### Gettext `__()` function
The `__()` function is defined in `config/functions.php` file.  
Composer is configured to autoload this file in `composer.json`:
```json
