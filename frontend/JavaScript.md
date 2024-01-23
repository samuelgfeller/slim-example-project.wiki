* [Introduction](#introduction)
* [ES6 Modules](#es6-modules)
* [Ajax](#ajax)
* [Contenteditable fields](#contenteditable-fields)

## Introduction
To keep the project as simple and lightweight as possible, no JavaScript framework is used.  

The frontend is written in plain JavaScript and has no dependencies. 

## ES6 Modules
Since ES6, JavaScript has a module system. 
This makes it possible to handle dependencies easily and to structure the code.  

Instead of having to load all the scripts in the correct order in the HTML file,
the files (modules) containing relevant code can be imported in the script files themselves.

This way, the code from other JS files can be used easily everywhere in the frontend
application by simply importing it the file.

### Exporting functions and variables
Before a function or variable can be imported in another file, it has to be exported.  
This is done by adding the `export` keyword in front of the function or variable declaration.

File: `my-module.js`
```javascript
export const myVariable = 42;
export function myFunction() {
    // ...
}
```

### Importing modules
The exported functions and variables can be imported in another file by using the `import` keyword.  
IDEs like PHPStorm will automatically add the import statement when a function or variable from
another module is used.

File: `main-module.js`
```javascript
import {myVariable, myFunction} from './my-module.js';

console.log(myVariable); // 42
myFunction();
```

### Loading modules in HTML
Only the main module file that imports other modules has to be loaded in the HTML file.

This is done with the usual `<script>` tag, but with the added attribute `type="module"`.
```html
<script type="module" src="main-module.js"></script>
```

The browser will automatically cache this file and all the modules it requires, 
which means that when there is a change in one of the modules, the browser will 
not load the up-to-date version.

To fix this, a version number can be added to the file path as a query parameter.

```html
<script type="module" src="main-module.js?version=1.0.0"></script>
```

### Loading modules with versioning
This project uses the [template renderer](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering)
to solve the
[assets versioning](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering#asset-versioning)
issue. 

A template is responsible for loading the main module files as well as the other 
JS and CSS assets with the correct version number.

The path to the required module files is added to the template variables
in an array at the top of the template file.

File: `templates/template.html.php`
```php
// JS module
$this->addAttribute('jsModules', ['main-module.js',]);
```

The [Render JS and CSS Links](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering#render-js-and-css-links)
section shows how the `<link>` and `<script>` tags are rendered in the template.

### JS module cache busting
Adding a version number to the module file that is required in the HTML file does not 
break the cache of the imported modules.  

They are loaded by the scripts themselves, and the template renderer has nothing to do 
with the content of the modules. 

The section [JS Import Cache Busting](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering#js-import-cache-busting)
explains how a little PHP script goes through the JS files and adds a version number
to the import statements.

## Ajax



## Contenteditable Fields