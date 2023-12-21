Automated testing is a huge help when developing or maintaining software because 
it allows us to catch bugs early and greatly increase the confidence that the application 
works as intended after doing changes in the code.

The code is tested with test cases that execute a function or action and then compare the 
actual result with the expected result.

Two main types of functional white-box software testing are unit testing and integration testing.

## Types of Tests

### Unit Tests
Unit tests focus on testing individual units of code, such as functions, classes, 
or modules, in isolation.  
The goal is to ensure that each unit operates as expected and produces the correct 
results independently of other parts of the software.

### Integration Tests
Integration tests focus on testing how different units or modules of code work 
together as a cohesive system.   
It evaluates the interactions between these components 
to ensure that they communicate and function correctly as a whole. 

Integration tests involve simulating user interactions by creating HTTP requests 
that traverse all the 
[layers](https://github.com/samuelgfeller/slim-example-project/wiki/Architecture)
of the backend, communicate with the database and other adapters, and return a response.

That way, the overall behavior of the application can be tested efficiently and easily.


### Unit Tests vs. Integration Tests
For unit testing, only the unit under test is tested in isolation, which means that 
all dependencies surrounding this unit must be replaced by test doubles (mocks, stubs, etc.)
with predefined return values.  
This takes time and effort to set up and maintain.  
If a dependency changes, for example, a function name, a parameter, or a return value type, 
the test double has to be updated as well in the test case.   

Unit tests are very precise but also not flexible and are tightly coupled to the implementation.  
This makes sense in some cases, for e.g. when developing a library or when a complex critical 
function needs to be tested thoroughly to ensure it works as expected.  
But in a lot of cases in real-world web applications, it's not worth the effort to test 
every single component individually when they can be tested together with few lines of code
with integration tests.  

It can even be counterproductive. 
If the code is refactored, the unit tests have to 
be refactored as well, which not only increases the workload but also makes them not a 
good indicator if the application still works like before.  

Ideally, a test should be green before and after the refactoring.   
This is when writing tests actually makes sense. 
They make sure that the application works as intended, are relatively easy to write
and robust to changes in the code, meaning they don't have to be re-written all the time. 


