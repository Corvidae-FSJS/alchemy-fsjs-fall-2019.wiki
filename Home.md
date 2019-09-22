Welcome to the alchemy-fsjs-fall-2019 wiki!

## Prep: engineering Topics
##**How to Solve Programming Problems:**

Common Mistakes:
Improper Allocation of Time
Diving into code right away and not spending upfront time to work on the problem.
Not taking the time to understand the problem completely before trying to solve it.
Trying to over solve a problem on the first iteration.

A Set Of Simple Steps:
Read the problem completely twice.Solve the problem manually with 3 sets of sample data.Optimize the manual steps.Write the manual steps as comments or pseudo-code.Replace the comments or pseudo-code with real code.Optimize the real code.As much as 70% of our time should be spent in steps 1-3.If a problem involves multiple large steps or is very complicated find a way to cut the problem directly in half and then follow the process above for each half.

**Pretend Your Time is Worth ,000/Hour and You’ll Become 100x More Productive:**

This article was a giant waste of time to read.  Telling people to act like their time is worth more makes people feel more hopeless when they can't afford to not be busy because we live in a shitty society directed by capitalism that values being busy, and forces people to constantly give of themselves so that few elites can live lives of luxury. If you have the kind of mindset that allows you to not do anything that is directly worthwhile to you, you're probably a rich sociopath that can afford not to do any everyday work and hasn't had to struggle through working multiple jobs, raising kids themselves, or maintain positive healthy relationships.  This reading was a ridiculous waste of my time.  Glad I only skimmed it's elitist bullshit.

**How to think like a programmer — lessons in problem solving:**

1. Understand: Break the porblem down so you can explain it in plain english
2. Plan: Make a plan and follow it, but be willing to change when encountering a problem with your plan.
3. Divide: Break the problem up into smaller more easily solved problems, solve those, and then connect the solutions together.
4. Stuck: If you get stuck, debug, try to figure out where you went wrong.  Reassess, look at the problem from another perspective. Research, google around to find what others have done with your problem or similar problems.  Look for solutions to your small problems not your large problem.

Practice These Steps Over and Over


**5 Whys and 5 Hows:**

What It Is:
The five whys and five hows are used for drilling down into a problem and to develop the details of a solution to a problem.

When to Use It:
When we want to push a team investigating a problem to delve into more details of the root causes. Can be used with brainstorming and the solution-and-effect diagram to develop more details of a solution to a problem under consideration. Both methods are techniques to expand the horizon of a team searching for answers. These two techniques force a team to develop a better and more detailed understanding of a problem or solution.

How to Use It:
Draw a box at the top of a piece of flip chart paper and write down the problem or solution to be explored.
Below the statement box draw five lines in descending order.
Ask the “Why” or “How” question five times and write the answers on the lines drawn from number one to five.

****Five whys of less vigorous exercise:****
Too much TV and video games  Why?
Few community-sponsored recreation programs  Why?
No family recreational activities  Why?
No safe play area  Why?
Lack of resources  Why?
Five hows of more vigorous exercise:Less TV and video games  How?
More community-sponsored recreation programs  How?
More family recreational activities  How?
Safe play areas  How?
Additional resources  How?


## Reading 01: Node Ecosystem

In node module wrappers are used to contain functions in a module rather than being open in the global object. They can then be exported and used elsewhere. 

TDD steps Red, Green, Refactor. 
Red is not passing test
Green is passing test
Refactor your code to be simple and efficient

Instead of using string concatenation you can put all your strings into an array and use join() to string them together.  JavaScript implementations run joins slightly faster than string concatenates. 


## Reading 02: Classes, Inheritance, Functional Programming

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


## Reading 03: Async

In a **synchronous programming model**, things happen one at a time. When you call a function that performs a long-running action, it returns only when the action has finished and it can return the result. This stops your program for the time the action takes. 

An **asynchronous model** allows multiple things to happen at the same time.When you start an action, your program continues to run. When the action finishes, the program is informed and gets access to the result . 

A **promise** is an asynchronousaction that may complete at some point and produce a value.  
To get the result of a promise, you can use its then method. This registers a callback function to be called when the promise resolves and produces a value.You can add multiple callbacks to a single promise, and they will be called,even if you add them after the promise has already resolved (finished).But that’s not all the then method does. It returns another promise, which resolves to the value that the handler function returns or, if that returns a promise, waits for that promise and then resolves to its result.It is useful to think of promises as a device to move values into an asynchronous reality. A normal value is simply there. A promised value is a value that might already be there or might appear at some point in the future.   

**Two rules for defining an error-first callback:**

1. The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument.

2. The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument.

## Reading 04: Data Modelling

**Data modeling is the process of creating a data model for the data to be stored in a Database. A data model is a conceptual representation of:**
Data objects
Associations between different data objects
Rules

**The two types of Data Models techniques:**
Entity Relationship (E-R) Model
UML (Unified Modelling Language)

**The primary goals of using data model are:**
Ensuring accurately represented data objects.
Helping design the database at the conceptual, physical and logical levels.
Defining the relational tables, primary and foreign keys and stored procedures.
Is used by database developers to create a physical database.
Helping to identify missing and redundant data.
In the long run, it makes your IT infrastructure upgrades and maintenance cheaper and faster by providing a clear plan for your data.

### There are mainly three different types of data models:
1. **Conceptual**: Defines WHAT the system contains. Created by Business stakeholders and Data Architects. The purpose is to organize, scope and define business concepts and rules.
The main aim of this model is to establish the entities, their attributes, and their relationships. In this Data modeling level, there is hardly any detail available of the actual Database structure.
2. **Logical**: Defines HOW the system should be implemented regardless of the DBMS. Created by Data Architects and Business Analysts. The purpose is to developed technical map of rules and data structures.
Defines the structure of the data elements and set the relationships between them. The advantage of the Logical data model is to provide a foundation to form the base for the Physical model.
3. **Physical**: Describes HOW the system will be implemented using a specific DBMS system. Created by DBA and developers. The purpose is actual implementation of the database.
A Physical Data Model describes the database specific implementation of the data model. It offers an abstraction of the database and helps generate schema. 

### Highlights:
Data modeling is the process of developing data model for the data to be stored in a Database.
Data Models ensure consistency in naming conventions, default values, semantics, security while ensuring quality of the data.
Data Model structure helps to define the relational tables, primary and foreign keys and stored procedures.
There are three types: conceptual, logical, and physical.
Conceptual data model establishes the entities, their attributes, and their relationships.
Logical data model defines the structure of the data elements and set the relationships between them.
A Physical Data Model describes the database specific implementation of the data model.
The main goal of a designing data model is to make certain that data objects offered by the functional team are represented accurately.
The biggest drawback is that even smaller change made in structure require modification in the entire application






