## What is this project?

This repository showcases the implementation of a simple yet robust architecture with a wide variety of backend and
frontend features built using the
[Slim](https://www.slimframework.com/) micro-framework.

The primary goal of this project is to provide a modern codebase with a scalable structure and
a range of practical features. These can serve as learning examples or be adapted for developing new
applications.

External library dependencies are kept to a minimum to facilitate maintenance and ensure long-term viability.

<details>
<summary><h2>Features</h2></summary>
All features were developed with an effort to ensure maximum user-friendliness. 
Frontend has to be intuitive, aesthetically pleasing, minimalistic, and functional.

The project is currently designed for non-profit organizations or foundations that require a platform
to manage and maintain a record of communication through notes of people they assist.

**Project components:**

* Authentication (login) and authorization (permissions)
* Account verification and password reset via email link and token
* Protection against rapid fire and distributed brute force attacks (time throttling and
  captcha) - [docs](https://github.com/samuelgfeller/slim-example-project/blob/master/docs/security-concept.md)
* Localization - English, German and French
* Flash messages
* Request body and input validation
* Template rendering with native PHP syntax
* An intuitive method for editing values in the browser using "contenteditable"
* Dark theme
* Custom error
  handler - [docs](https://github.com/samuelgfeller/slim-example-project/blob/master/docs/error-handling.md)
* Integration testing with fixtures and data
  providers [docs](https://github.com/samuelgfeller/slim-example-project/blob/master/docs/testing/testing-cheatsheet.md)
* Database migrations and
  seeding [docs](https://github.com/samuelgfeller/slim-example-project/blob/master/docs/cheatsheet.md#database-migrations)

**Application components demonstrating real-world features:**

* Users with 4 different roles and different permissions
* User management for administrators
* User activity history
* Client creation and mutation with status and attributed user
* Client list filtering by text input and filter chips
* Note creation and mutation for clients with different permissions
* Notes hidden from unauthorised users
* Dashboard with panels

</details>

## View demo

Link: [Login](https://demo.slim-example-project.samuel-gfeller.ch)  
Usernames: `admin@user.com` | `managing-advisor@user.com` | `advisor@user.com` | `newcomer@user.com`  
Password: `12345678`  
The database is reset every hour.

## Purpose of this project

There is a ton of great content on the internet about learning how to write clean and sustainable code,
but I found myself wishing and searching for more than just skeleton projects or general documentations
when I wanted to learn how to do more complex things within the scope of a potential real-world application.
I never found resources such as an open-source, efficient implementation of all the features surrounding a
full-sized project.

This is what I tried to do here. I wanted to create a project that is not only a skeleton but also
contains a lot of practical examples of how to implement features that are often needed in real-world
applications.

One example of the things I desperately searched when I wanted to learn how to build a scalable project
were complex integration test cases such as authorization of actions with different roles in different
contexts.   
This project provides that and also documentation along with it in the
[testing](https://github.com/samuelgfeller/slim-example-project/wiki/Testing) documentation and
[testing cheatsheet](https://github.com/samuelgfeller/slim-example-project/wiki/Testing-cheatsheet).
It also adresses _what_ should be tested.

Another example is the implementation of a robust security concept. How to protect against brute force
attacks? Or XSS attacks or against email spamming?  
Probably not perfect but there is a relatively simple
[implementation](https://github.com/samuelgfeller/slim-example-project/wiki/Security) of these
concepts in this project.

Authorization, localization, validation, error handling, database migrations and lightweight
PHP template rendering are other examples of features where it was hard to find 
open-source lightweight real-world-like implementations.

Of course there are big frameworks that have answers to all these problems, but I find them often
too complex, where the code makes too much "behind the scenes" combined with a high dependency
and time-consuming refactoring on version changes.

I prefer to carefully choose single libraries where they make most sense and maintain the rest
of the codebase myself to stay in control, keep it lightweight, performant and tailored to my needs.

## Disclaimer
This project and its documentation are the result of my personal learning process in the last 6 years
in trying to create the best possible template app with lots of real world examples.  
I'm making what wish I had when I started getting seriously into web development.  

The codebase is big and thus lots of subjective decisions had to be made that may not be the best
long-term solution even though that always was my primary goal throughout the development.   

I worked closely with the software architect Daniel Opitz and was heavily inspired by his books, 
articles, tutorials and his slim skeleton-project.  

Basically, this is my take on what a modern and efficient web app could look like with today's
tech, and I intend to use this code as base for my future projects.



