To make the application accessible to people who speak different languages, translation
is an important feature.

PHP natively supports localization system **gettext** which is great because there is no need
for an external library. 
It is also rapid and efficient.

For the gettext to load, `extension=gettext` must be enabled in the `php.ini` file.

## Implementing Localization with Gettext in PHP
All translatable strings are wrapped in a function called `__()` which is an 
alias for `gettext()`.

The translation to the available languages are in `.po` and `.mo` files 
stored in the project.

The PHP function `setlocale` tells gettext which language it should use.

Now, whenever the function `__()` is used, gettext will automatically take 
the correct translation based on the locale.

## Gettext `__()` function
The `__()` function is defined in `config/functions.php` file.  
Composer [is configured](https://github.com/samuelgfeller/slim-example-project/wiki/Composer-Setup#autoloading)
to autoload this file for every request so that the function is available globally,
in the backend and PHP templates.

File: `config/functions.php`
```php
function __(string $message, ...$context): string
{
    $translated = gettext($message);
    if (!empty($context)) {
        // If context is provided, replace placeholders in the translated string
        $translated = vsprintf($translated, $context);
    }

    return $translated;
}
```
The context parameter is optional and uses the argument unpacking or "splat operator" `...`
which allows passing an arbitrary number of arguments to the function that will be wrapped
in an array.   
This means that the following string with variable content could be translated like this:  
```php
__('The %s contains %d monkeys and %d birds.', 'tree', 5, 3);
```
`%s` is a placeholder for a string and `%d` for a number. 
See other specifiers [here](https://www.php.net/manual/en/function.vsprintf.php).

## Translations
The gettext translations are in `.po` and `.mo` files.
* `.po` files (Portable Object files) are text files that contain the original 
  text and the translated text for each string in the application. They are 
  human-readable and editable.
* `.mo` files (Machine Object files) are binary files that are generated from 
 `.po` files. 
 They are used by the gettext library during runtime to quickly look up translations 
 and are not meant to be manually edited.

The translation files are located in the `resources/translations/` directory.   
Inside is a subdirectory for each language e.g. `de_CH`, `fr_CH` and then another subdirectory `LC_MESSAGES` 
where the `.po` and `.mo` files are located.  
This is how gettext expects the files to be structured.
 
### Creating a new translation file
Download the free [Poedit](https://poedit.net/download) application.

If there is already an existing `.po` or `.pot` file, 
you can go to `File > New from POT/PO file` and select the `.pot` file or change the filetype to search
for `.po` files. 
This will import all the words that must be translated as well as path configurations.

If there is no `.po` file yet, create a new one by going to `File > New...` and select the language.   
<img src="poedit-img/create-new.png" width="200">

The default source language is english and doesn't need a translation file.  

Then go to `File > Save` and save the `.po` file as follows:
```
resources/translations/[language]_[country]/LC_MESSAGES/messages_[language]_[country].po
```
`[language]` is the language code in lowercase and `[country]` is the country code in uppercase.   
E.g. `resources/translations/de_CH/LC_MESSAGES/messages_de_CH.po`.

Then the paths that should be scanned for translatable strings must be configured.   
This can be done by clicking on the `+` icon in `Translations > Properties > Sources paths`.  
To include frontend JS files, PHP templates, and the backend PHP files, the following paths must be added:
* `src/`
* `templates/`
* `public/`

<img src="poedit-img/source-path.png" width="320">

For Poedit to actually detect the translatable strings, we must tell it that they are in the `__()` function.  
This is done by going to `Translations > Properties > Source Keywords` and adding `__` to the list of keywords.
<img src="poedit-img/source-keywords.png" width="320">

Now the list of translatable strings can be refreshed using `Update from code` button in the toolbar.
<img src="poedit-img/update-from-code.png" width="400">

Save the file and the `.mo` file will be generated automatically.

When translating, I recommend downloading the desktop app [DeepL](https://www.deepl.com/translator) 
that can automatically translate strings when copying a word twice `CTRL + C + C`.

## Setting the locale in PHP

### Configuration
The available languages and default locale are in the `config/defaults.php` file:

```php
$settings['locale'] = [
    'available' => [
        'en' => 'en_US',
        'de' => 'de_CH',
        'fr' => 'fr_CH',
    ],
    'default' => 'en_US',
];
```

### Set the language
The language is set in the `LocaleHelper`.