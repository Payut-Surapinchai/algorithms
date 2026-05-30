## Answering the 6 Questions

### What is a higher-order function and how is it different from a functor? 

Higher-order function is a function that takes another function as its argument, or a function that returns another function

On the other hand, functors are callable object, usually affiliated with classes and the instance of the class. 

 These 2 are different because functors are callable objects from class where as higher-order function are functions that operate on other functions.


### What are first-class objects?  What is the significance of functions being first-class objects? 

First-class objects are objects that can be assigned to variables, passed as arguments in other functions, can be returned from other functions, and can be stored in data structures. An easy example is a function in Python. 

The importance of first-class objects are that they can be treat like any other object, they can be used in recursive functions, higher-order functions, decorators, etc.

### What are inner functions?  What is the major benefit of inner functions and why is it important for decorators 

Inner functions are functions that is defined inside another function (wrapper function for a decorator is a good example).

Benefit:
- inner functiont enables encapsulation to keep logic hidden from global scope
-  allows the inner function to be able to use variables from outer function
- inner function is a  key way of making decorators in Python

It's important for decorators because decorators utilize "wrapper" which is a function that is defined inside of another function to do function call and return the results.

### Discuss the benefits and drawbacks of using decorators in Python.

Benefits of decorators:
- code reusability: don't have to write the same function over and over
- you can call the function using decorator when you want to call it with another function
- keep code clean and readable

Drawbacks of decorators:
- sometimes it can obscure the function calls due to the wrapper function inside which may be confusing
- hard to debug because sometimes we may get lost in the inner functions and such, especially since we are calling multiple functions at a time
- if overused, it can make the code messy rather than cleann clean

### Why @ symbol is called syntactic sugar?  What's the biggest advantage of using it when decorators are used? 
Syntactic sugar is a fancy word for saying that this statement could also be written explicitly.

The biggest advantage of using it when decorators are used are that it keeps the code clean, it lets you avoid writing long lines of code every implementation, and it's easy to apply to other functions.

### How would it help Python's weak encapsulation of Class?   (Hint: google "Python @Property decorator")
It lets you enforce private/protected members like C++, you can control the access to the attributes in the decorator elegantly. For example, you may have attributes in decorator called "property", you can just apply this decorator on other functions to access the functionality of that function without showing the function to other users or programmers.
