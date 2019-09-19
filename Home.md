Welcome to the alchemy-fsjs-fall-2019 wiki!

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






