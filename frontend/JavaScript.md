* [Introduction](#introduction)
* [ES6 Modules](#es6-modules)
* [Ajax](#ajax)
* [Contenteditable fields](#contenteditable-fields)

# Introduction

To keep the project as simple and lightweight as possible, no JavaScript framework is used.

The frontend is written in plain JavaScript and has no dependencies for maximum longevity.

# ES6 Modules

Since ES6, JavaScript has a module system.
This makes it possible to handle dependencies easily and to structure the code.

Instead of having to load all the scripts in the correct order in the HTML file,
the files (modules) containing relevant code can be imported in the script files themselves.

This way, the code from other JS files can be used easily everywhere in the frontend
application by simply importing it the file.

## Exporting functions and variables

Before a function or variable can be imported in another file, it has to be exported.  
This is done by adding the `export` keyword in front of the function or variable declaration.

File: `my-module.js`

```javascript
export const myVariable = 42;

export function myFunction() {
    // ...
}
```

## Importing modules

The exported functions and variables can be imported in another file by using the `import` keyword.  
IDEs like PHPStorm will automatically add the import statement when a function or variable from
another module is used.

File: `main-module.js`

```javascript
import {myVariable, myFunction} from './my-module.js';

console.log(myVariable); // 42
myFunction();
```

## Loading modules in HTML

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

## Loading modules with versioning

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

## JS module cache busting

Adding a version number to the module file that is required in the HTML file does not
break the cache of the imported modules.

They are loaded by the scripts themselves, and the template renderer has nothing to do
with the content of the modules.

[JS Import Cache Busting](https://github.com/samuelgfeller/slim-example-project/wiki/Template-rendering#js-import-cache-busting)
explains how a version number can be added to the import statements programmatically.

# Ajax

With [Ajax](https://developer.mozilla.org/en-US/docs/Glossary/AJAX), the frontend
can send and retrieve data from a server asynchronously (in the background) without
interfering with the behavior of the loaded page.

There are two ways to send an Ajax request: XMLHttpRequest and `fetch()`.

> Initially Ajax was implemented using the XMLHttpRequest interface, but the `fetch()`
> API is more suitable for modern web applications: it is more powerful, more flexible,
> and integrates better with fundamental web app technologies such as service workers.

Source: [mdn web docs](https://developer.mozilla.org/en-US/docs/Glossary/AJAX)

## Request with `fetch()`

Mozilla has an
[excellent article](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Fetching_data)
with an example on how fetch data using the `fetch()` API.

Below is an example of a `fetch()` request that sends a JSON `PUT` request to the server.

```js
fetch('url', {
    method: 'PUT',
    headers: {"Content-type": "application/json"},
    body: JSON.stringify(formData)
}).then(async response => {
    if (!response.ok) {
        // Display flash message to user
        await handleFail(response);
        // Throw error so it can be caught in catch block
        throw new Error('Response status not 2xx. Status: ' + response.status);
    }
    // Returns promise which resolves to the response body as JSON
    return response.json();
});
```

## Project Ajax functions

This project has a functions for CRUD operations that send the request to the server
with the correct headers and return a promise that resolves to the json data.

If the request fails, the `fail-handler.js` displays a flash message to the user
with the appropriate error message.  
Then, an exception is thrown so that it can be caught in a catch block.

The catch block is not implemented in the function that makes the Ajax request,
so that the calling function can implement it
in case there is some logic to be executed when the request fails.

### Fail handler

The fail handler goes through the response and informs the user about the error.

The behaviour of the fail handler and the information inside the flash message differs
depending on the status code.
Here is a list of common status codes:

* `401 Unauthorized`: The user is not authenticated. The user is redirected to the login page
  with the redirect back url in the query string.
* `403 Forbidden`: The user is authenticated but does not have the required privileges.
  The flash message informs the user about the missing privileges.
* `404 Not Found`: The requested resource was not found. The URL is invalid.
* `422 Unprocessable Entity`: The request body contains invalid form data.
  The error for each field is displayed in the form and no flash message is displayed.
* `500 Internal Server Error`: There was an error on the server.

### Fetch data - `GET` request

To get data from the server, the `fetchData()` function can be used.

It sends a `GET` request to the server and returns a promise that resolves to the response body as JSON.

#### Usage example

The only parameter is the route after the base path (e.g. `users/1`).

```js
fetchData('users?param=1')
    .then(jsonResponse => {
        // Code
    })
    .catch(error => {
        console.error(error);
    });
```

#### Ajax function

<details>
  <summary>File: <code>public/assets/general/ajax/fetch-data.js</code></summary>

```js
/**
 * Sends a GET request and returns result in promise
 *
 * @param {string} route the part after base path (e.g. 'users/1'). Query params have to be added with ?param=value
 * @return {Promise<details>}
 */
export function fetchData(route) {
    return fetch(basePath + route, {method: 'GET', headers: {"Content-type": "application/json"}})
        .then(async response => {
            if (!response.ok) {
                await handleFail(response);
                throw response;
            }
            return response.json();
        });
    // Without catch block to let the calling function implement it
}
```

</details>

### Submit update - `PUT` request

The submit update function sends a `PUT` request to the server with the given form data.

* The first parameter is an object with the form field names as keys and the values as values
* The second parameter is the route after the base path (e.g. `users/1`)
* The third parameter is optional for field id of the field that should display the
  validation error message in case the request fails with a `422 Unprocessable Entity` status code.

This function is mainly used to submit one value at a time. It only supports the
validation error placement for one field.

More complex forms in modal boxes use the [`submitModalForm()`]() function.

#### Usage example

```js
let select = fieldContainer.querySelector('select');

select.addEventListener('change', () => {
    submitUpdate(
        // In square brackets to use the value of the variable as key
        {[select.name]: select.value},
        `users/1`,
    ).then(responseJson => {
        // Code
    }).catch(error => {
        console.error(error);
    });
});
```

#### Ajax function

<details>
  <summary>File: <code>public/assets/general/ajax/submit-update-data.js</code></summary>

```js
/**
 * Send PUT update request.
 * Fail handled by handleFail() method which supports forms
 * On success validation errors are removed if there were any and response json returned
 *
 * @param {object} formFieldsAndValues {field: value} e.g. {[input.name]: input.value}
 * @param {string} route after base path (e.g. clients/1)
 * @param domFieldId field id to display the validation error message for the correct field
 * @return Promise with as content server response as JSON
 */
export function submitUpdate(formFieldsAndValues, route, domFieldId = null) {

    return fetch(basePath + route, {
        method: 'PUT',
        headers: {"Content-type": "application/json"},
        body: JSON.stringify(formFieldsAndValues)
    })
        .then(async response => {
            if (!response.ok) {
                await handleFail(response, domFieldId);
                throw new Error('Response status not 2xx. Status: ' + response.status);
            }
            // Remove validation error messages if there are any
            removeValidationErrorMessages();
            return response.json();
        });
}
```

</details>

### Submit modal form - `POST`  / `PUT` request

In this project currently, all forms except the login form are in modal boxes.

The process of submitting a form in a modal box is always the same:

* Check if the form is valid
* Serialize form data
* Disable form fields while request is being sent
* Send request to server
* Close modal box on success / enable form fields and show errors on fail

The `submitModalForm()` function does all of this and returns a promise that resolves to
the response body as JSON.

These are the parameters:

1. HTML id of the form
2. Route after the base path (e.g. `users`)
3. HTTP method (e.g. `POST` or `PUT`)

#### Usage example

```js
submitModalForm('create-user-modal-form', 'users', 'POST')
    .then((responseJson) => {
        // Inform user about success
        displayFlashMessage('success', translated['User created successfully']);
        // Reload user list
        loadUserList();
    }).catch(error => {
        console.error(error);
    })
```

#### Ajax function

<details>
  <summary>File: <code>public/assets/general/ajax/submit-modal-form.js</code></summary>

```js
/**
 * Retrieves form data, checks form validity, disables form, submits modal form and closes it on success
 *
 * @param {string} modalFormId
 * @param {string} moduleRoute POST module route like "users" or "clients"
 * @param {string} httpMethod POST or PUT
 * @return Promise with as content server response as JSON
 */
export function submitModalForm(
    modalFormId, moduleRoute, httpMethod
) {
    // Check if form content is valid (frontend validation)
    let modalForm = document.getElementById(modalFormId);
    if (modalForm.checkValidity() === false) {
        // If not valid, report to user and return void
        modalForm.reportValidity();
        // If nothing is returned "then()" will not exist; add "?" before the call: submitModalForm()?.then()
        return;
    }

    // Serialize form data before disabling form elements
    let formData = getFormData(modalForm);

    // Disable form to indicate that the request is made
    // This has to be after getting the form data as FormData() doesn't consider disabled fields
    toggleEnableDisableForm(modalFormId);

    return fetch(basePath + moduleRoute, {
        method: httpMethod,
        headers: {"Content-type": "application/json"},
        body: JSON.stringify(formData)
    })
        .then(async response => {
            if (!response.ok) {
                // Re enable form if request is not successful
                toggleEnableDisableForm(modalFormId);
                // Default fail handler
                await handleFail(response);
                // Throw error so it can be caught in catch block
                throw new Error('Response status: ' + response.status);
            }
            closeModal();
            return response.json();
        });
}
```

The `getFormData()` and `toggleEnableDisableForm()` functions are
in implemented in `public/assets/general/page-component/modal/modal-form.js`.

</details>

### Submit delete - `DELETE` request

To delete a resource, the `submitDelete()` function can be used.

It accepts the route after the base path (e.g. `users/1`) as parameter and returns
a promise that resolves to the response body as JSON.

#### Usage example

```js
document.querySelector('#delete-client-btn')?.addEventListener('click', () => {
    const title = translated['Are you sure that you want to delete this client?'];
    createAlertModal(title, '', () => {
        submitDelete(`clients/1`).then(() => {
            // Redirect to client list page if request was successful
            location.href = `clients/list`;
        });
    });
});
```

```js
/**
 * Send DELETE request.
 *
 * @param {string} route after base path (e.g. 'users/1')
 * @return Promise with as content server response as JSON
 */
export function submitDelete(route) {
    return fetch(basePath + route, {
        method: 'DELETE',
        headers: {"Content-type": "application/json"}
    })
        .then(async response => {
            if (!response.ok) {
                await handleFail(response);
                // Throw error so it can be caught in catch block
                throw new Error('Response status: ' + response.status);
            }
            return response.json();
        });
}
```

## Contenteditable Fields