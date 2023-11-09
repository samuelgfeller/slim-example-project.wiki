This project strives to follow the five 
[SOLID](https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) 
principles, and the Single Responsibility Principle
is the first one of these principles. It states that a class should have only one reason to change
and only a single responsibility. This cannot be said of a controller, which is responsible for
multiple actions.

Separating each use-case into its own class helps in ensuring that each part of the codebase 
has a clear, focused purpose, making the code more maintainable, understandable and adaptable 
to change.  
Additionally, having a single responsibility, a class or module becomes less likely to be affected
by modifications in other parts of the system and encourages a better separation of concerns.

This will inevitably lead to more classes, but they will be smaller, tailored to exactly one
use-case.  
I find such specific classes easier to find in a project (hint `CTRL + N` in PHPStorm) than 
individual functions in big cluttered classes.



Instead of being scared to have some duplications when use-cases use some of the same fields
or to have too many classes, it's way more scalable and simple to understand and maintain
than complex mechanisms to avoid using the same field name string twice at all cost 
[like I did]() and then [reverted]().

A worry for a long time for me was if a field name for instance is changed, it would have to be changed
everywhere and if one entity would be used there would be only one place to change it. But this view 
radically changed when I realized that those changes are often simple and solved by search and replace 
`Ctrl + Shift + R`. It's so worth having to change something trivial at more places when we can make it
easy to change the "logic" of a use-case without having to worry about other use-cases at all. 


Such result data objects should really only be used for a specific use case such as client read page. 
If it starts to serve multiple use cases even with slightly different requirements, it quickly 
becomes bigger and bigger with more attributes. 
This makes it hard to maintain because:
1. For every little change, all the use cases where the result DTO is being used will be affected which 
 can lead to unexpected side effects if not every use case is meticulously tested. 
2. There would be multiple reasons (as many as there are use cases using it) for it to change so 
more things likely to go wrong.
3. Every use case would probably need its own attributes or workarounds 
which quickly clutters the Result object and makes it more complex and less flexible for bug-free changes.
It's a vicious circle.

This is why the [Single Responsibility Principle](), 
and high cohesion is so important.

So in the best case, it's more work to maintain properly because a lot more can go wrong. 
In the worst case, it's a ticking time bomb.