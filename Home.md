Welcome to the alchemy-fsjs-fall-2019 wiki!

First Post. Test.

Reading 01: Node Ecosystem

In node module wrappers are used to contain functions in a module rather than being open in the global object. They can then be exported and used elsewhere. 

TDD steps Red, Green, Refactor. 
Red is not passing test
Green is passing test
Refactor your code to be simple and efficient

Instead of using string concatenation you can put all your strings into an array and use join() to string them together.  JavaScript implementations run joins slightly faster than string concatenates. 


Read 02: Classes, Inheritance, Functional Programming

A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.

Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.

In JavaScript, any function can create new objects. When it’s not a constructor function, it’s called a factory function.

Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects.

Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance.

Functions created for the purpose of extending existing objects are commonly referred to as functional mixins. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data.

Privileged methods are any methods defined within the closure’s function scope, which gives them access to the private data.

Favor object composition over class inheritance

Class inheritance creates is-a relationships with restrictive taxonomies, all of which are eventually wrong for new use-cases. But it turns out, we usually employ inheritance for has-a, uses-a, or can-do relationships.

Composition is:
Simpler
More expressive
More flexible

A stamp is a composable factory function that returns object instances based on its descriptor





