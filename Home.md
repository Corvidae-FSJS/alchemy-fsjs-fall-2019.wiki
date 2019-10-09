Welcome to the alchemy-fsjs-fall-2019 wiki!

## Prep: Engineering Topics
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

## Reading 05: Data Modeling With NoSQL Database Modeling

**SQL vs NoSQL: High-Level Differences**

-SQL databases are primarily called Relational Databases (RDBMS); whereas NoSQL database are primarily called non-relational or distributed database.

-SQL databases are table based databases whereas NoSQL databases are document based, key-value pairs, graph databases or wide-column stores. This means that SQL databases represent data in form of tables which consists of n number of rows of data whereas NoSQL databases are the collection of key-value pair, documents, graph databases or wide-column stores which do not have standard schema definitions which it needs to adhered to.

-SQL databases have predefined schema whereas NoSQL databases have dynamic schema for unstructured data.

-SQL databases are vertically scalable whereas the NoSQL databases are horizontally scalable. SQL databases are scaled by increasing the horse-power of the hardware. NoSQL databases are scaled by increasing the databases servers in the pool of resources to reduce the load.

-SQL databases uses SQL (structured query language) for defining and manipulating the data. In NoSQL database, queries are focused on collection of documents. Sometimes it is also called as UnQL (Unstructured Query Language). The syntax of using UnQL varies from database to database.

-For complex queries: SQL databases are a good fit for the complex query intensive environment whereas NoSQL databases are not a good fit for complex queries. On a high-level, NoSQL don’t have standard interfaces to perform complex queries, and the queries themselves in NoSQL are not as powerful as SQL query language.

-For the type of data to be stored: SQL databases are not best fit for hierarchical data storage. NoSQL database fits better for the hierarchical data storage as it follows the key-value pair way of storing data similar to JSON data. NoSQL database are highly preferred for large data set. Hbase is an example for this purpose.

-For scalability: In most typical situations, SQL databases are vertically scalable. You can manage increasing load by increasing the CPU, RAM, SSD on a single server. On the other hand, NoSQL databases are horizontally scalable. You can just add few more servers easily in your NoSQL database infrastructure to handle the large traffic.

-For high transactional based application: SQL databases are best fit for heavy duty transactional type applications, as it is more stable and promises the atomicity as well as integrity of the data. While you can use NoSQL for transactional purposes, it is still not comparable and stable enough in high load and for complex transactional applications.

-Excellent support are available for all SQL database from their vendors. There are also lot of independent consultations who can help you with SQL database for a very large scale deployments. For some NoSQL database you still have to rely on community support, and only limited outside experts are available for you to setup and deploy your large scale NoSQL deployments.

-For properties: SQL databases emphasizes on ACID properties (Atomicity, Consistency, Isolation and Durability) whereas the NoSQL database follows the Brewers CAP theorem (Consistency, Availability and Partition tolerance)
For DB types: On a high-level, we can classify SQL databases as either open-source or close-sourced from commercial vendors. NoSQL databases can be classified on the basis of way of storing data as graph databases, key-value store databases, document store databases, column store database and XML databases.

**SQL database examples: **

MySql, Oracle, Sqlite, Postgres and MS-SQL. 

**NoSQL database examples: **

MongoDB, BigTable, Redis, RavenDb, Cassandra, Hbase, Neo4j and CouchDb  

## Reading 05: Linked Lists

A Linked List is a sequence of Nodes that are connected/linked to each other. The most defining feature of a Linked List is that each Node references the next Node in the link.

There are two types of Linked List - Singly and Doubly.

Terminology:
1. Linked List - A data structure that contains nodes that links/points to the next node in the list.
2. Singly - Singly refers to the number of references the node has. A Singly linked list means that there is only one reference, and the reference points to the Next node in a linked list.
3. Doubly - Doubly refers to there being two (double) references within the node. A Doubly linked list means that there is a reference to both the Next and Previous node.
4. Node - Nodes are the individual items/links that live in a linked list. Each node contains the data for each link.
5. Next - Each node contains a property called Next. This property contains the reference to the next node.
6.Head - The Head is a reference type of type Node to the first node in a linked list.
7. Current - The Current reference is a reference type of type Node that is currently being looked at. This node is traditionally used when traversing through a full linked list. When traversing, you typically reset the current to the head to guarantee you are starting from the beginning of the linked list.

One characteristic of linked lists is that they are linear data structures, which means that there is a sequence and an order to how they are constructed and traversed. We can think of a linear data structure like a game of hopscotch: in order to get to the end of the list, we have to go through all of the items in the list in order, or sequentially. Linear structures, however, are the opposite of non-linear structures. In non-linear data structures, items don’t have to be arranged in order, which means that we could traverse the data structure non-sequentially.  

The fundamental difference between arrays and linked lists is that arrays are static data structures, while linked lists are dynamic data structures. A static data structure needs all of its resources to be allocated when the structure is created; this means that even if the structure was to grow or shrink in size and elements were to be added or removed, it still always needs a given size and amount of memory. If more elements needed to be added to a static data structure and it didn’t have enough memory, you’d need to copy the data of that array, for example, and recreate it with more memory, so that you could add elements to it. On the other hand, a dynamic data structure can shrink and grow in memory. It doesn’t need a set amount of memory to be allocated in order to exist, and its size and shape can change, and the amount of memory it needs can change as well.
There are two major points to consider when thinking about how an algorithm performs: how much time it requires at runtime given how much time and memory it needs.  

Big O Notation is a way of evaluating the performance of an algorithm.  One way to think about Big O notation is a way to express the amount of time that a function, action, or algorithm takes to run based on how many elements we pass to that function. As far as linked lists go, however, the two types of Big O equations to remember are O(1) and O(n).  An O(1) function takes constant time, which is to say that it doesn’t matter how many elements we have, or how huge our input is: it’ll always take the same amount of time and memory to run our algorithm. An O(n) function is linear, which means that as our input grows (from ten numbers, to ten thousand, to ten million), the space and time that we need to run that algorithm grows linearly.

For a little contrast, we can also compare these two functions to something starkly different: an O(n²) function, which clearly takes exponentially more time and memory the more elements that you have. It’s pretty safe to say that we want to avoid O(n²) algorithms.A linked list is usually efficient when it comes to adding and removing most elements, but can be very slow to search and find a single element.


## Reading 07: HTTP and REST

HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web.  

**HTTP Basics**

HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations. To make this possible, it assumes very little about a particular system, and does not keep state between different message exchanges. This makes HTTP a stateless protocol.
 
Communication between a host and a client occurs, via a request/response pair. The client initiates an HTTP request message, which is serviced through a HTTP response message in return.  
 
**URLs**
At the heart of web communications is the request message, which are sent via Uniform Resource Locators (URLs).

**Verbs**
URLs reveal the identity of the particular host with which we want to communicate, but the action that should be performed on the host is specified via HTTP verbs.  
These request verbs are:
**GET:** fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.

**POST:** create a new resource. POST requests usually carry a payload that specifies the data for the new resource.

**PUT:** update an existing resource. The payload may contain the updated data for the resource.

**DELETE:** delete an existing resource.

There are some lesser used verbs that HTTP also supports:
**HEAD:** this is similar to GET, but without the message body. It's used to retrieve the server headers for a particular resource, generally to check if the resource has changed, via timestamps.

**TRACE:** used to retrieve the hops that a request takes to round trip from the server. Each intermediate proxy or gateway would inject its IP or DNS name into the Via header field. This can be used for diagnostic purposes.

**OPTIONS:** used to retrieve the server capabilities. On the client-side, it can be used to modify the request based on what the server can support.

**Status Codes**
With URLs and verbs, the client can initiate requests to the server. In return, the server responds with status codes and message payloads. The status code is important and tells the client how to interpret the server response. The HTTP spec defines certain number ranges for specific types of responses:

**1xx: Informational Messages**
This class of codes was introduced in HTTP/1.1 and is purely provisional. The server can send a Expect: 100-continue message, telling the client to continue sending the remainder of the request, or ignore if it has already sent it. HTTP/1.0 clients are supposed to ignore this header.

2xx: Successful
This tells the client that the request was successfully processed. The most common code is 200 OK. For a GET request, the server sends the resource in the message body. 
There are other less frequently used codes:
**202 Accepted:** the request was accepted but may not include the resource in the response. This is useful for async processing on the server side. The server may choose to send information for monitoring.
**204 No Content:** there is no message body in the response.
**205 Reset Content: **indicates to the client to reset its document view.
**206 Partial Content:** indicates that the response only contains partial content. Additional headers indicate the exact range and content expiration information.

**3xx: Redirection**
This requires the client to take additional action. The most common use-case is to jump to a different URL in order to fetch the resource.
**301 Moved Permanently:** the resource is now located at a new URL.
**303 See Other:** the resource is temporarily located at a new URL. The Location response header contains the temporary URL.
**304 Not Modified:** the server has determined that the resource has not changed and the client should use its cached copy. This relies on the fact that the client is sending ETag (Enttity Tag) information that is a hash of the content. The server compares this with its own computed ETag to check for modifications.

**4xx: Client Error**
These codes are used when the server thinks that the client is at fault, either by requesting an invalid resource or making a bad request. The most popular code in this class is 404 Not Found, which I think everyone will identify with. 404 indicates that the resource is invalid and does not exist on the server. The other codes in this class include:
**400 Bad Request:** the request was malformed.
**401 Unauthorized:** request requires authentication. The client can repeat the request with the Authorization header. If the client already included the Authorization header, then the credentials were wrong.
40**3 Forbidden:** server has denied access to the resource.
**405 Method Not Allowed:** invalid HTTP verb used in the request line, or the server does not support that verb.
**409 Conflict:** the server could not complete the request because the client is trying to modify a resource that is newer than the client's timestamp. Conflicts arise mostly for PUT requests during collaborative edits on a resource.

**5xx: Server Error**
This class of codes are used to indicate a server failure while processing the request. The most commonly used error code is 500 Internal Server Error. The others in this class are:
**501 Not Implemented:** the server does not yet support the requested functionality.
**503 Service Unavailable:** this could happen if an internal system on the server has failed or the server is overloaded. Typically, the server won't even respond and the request will timeout.

## **## Reading 08 Part 1: Express**

Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls.

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next.

Middleware functions can perform the following tasks:

Execute any code.
Make changes to the request and the response objects.
End the request-response cycle.
Call the next middleware function in the stack.
An Express application can use the following types of middleware:

Application-level middleware
Router-level middleware
Error-handling middleware
Built-in middleware
Third-party middleware

## Reading 08 Part 2: Express Routing

Routing
Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, see Basic routing.

You define routing using methods of the Express app object that correspond to HTTP methods; for example, app.get() to handle GET requests and app.post to handle POST requests. For a full list, see app.METHOD. You can also use app.all() to handle all HTTP methods and app.use() to specify middleware as the callback function (See Using middleware for details).

These routing methods specify a callback function (sometimes called “handler functions”) called when the application receives a request to the specified route (endpoint) and HTTP method. In other words, the application “listens” for requests that match the specified route(s) and method(s), and when it detects a match, it calls the specified callback function.

In fact, the routing methods can have more than one callback function as arguments. With multiple callback functions, it is important to provide next as an argument to the callback function and then call next() within the body of the function to hand off control to the next callback.

Route methods
A route method is derived from one of the HTTP methods, and is attached to an instance of the express class.

// GET method route
app.get('/', function (req, res) {
  res.send('GET request to the homepage')
})

// POST method route
app.post('/', function (req, res) {
  res.send('POST request to the homepage')
})
There is a special routing method, app.all(), used to load middleware functions at a path for all HTTP request methods. For example, the following handler is executed for requests to the route “/secret” whether using GET, POST, PUT, DELETE, or any other HTTP request method supported in the http module.

app.all('/secret', function (req, res, next) {
  console.log('Accessing the secret section ...')
  next() // pass control to the next handler
})
Route paths
Route paths, in combination with a request method, define the endpoints at which requests can be made. Route paths can be strings, string patterns, or regular expressions.

The characters ?, +, *, and () are subsets of their regular expression counterparts. The hyphen (-) and the dot (.) are interpreted literally by string-based paths.

If you need to use the dollar character ($) in a path string, enclose it escaped within ([ and ]). For example, the path string for requests at “/data/$book”, would be “/data/([\$])book”.

Route parameters
Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the req.params object, with the name of the route parameter specified in the path as their respective keys.

To define routes with route parameters, simply specify the route parameters in the path of the route as shown below.

app.get('/users/:userId/books/:bookId', function (req, res) {
  res.send(req.params)
})
Route handlers
You can provide multiple callback functions that behave like middleware to handle a request. The only exception is that these callbacks might invoke next('route') to bypass the remaining route callbacks. You can use this mechanism to impose pre-conditions on a route, then pass control to subsequent routes if there’s no reason to proceed with the current route.

Route handlers can be in the form of a function, an array of functions, or combinations of both.

Response methods
The methods on the response object (res) in the following table can send a response to the client, and terminate the request-response cycle. If none of these methods are called from a route handler, the client request will be left hanging.

app.route()
You can create chainable route handlers for a route path by using app.route(). Because the path is specified at a single location, creating modular routes is helpful, as is reducing redundancy and typos.

express.Router
Use the express.Router class to create modular, mountable route handlers. A Router instance is a complete middleware and routing system; for this reason, it is often referred to as a “mini-app”.

## Reading 09 API Server:


**router.param(name, callback)**
Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0.

**The parameters of the callback function are:**

req, the request object.
res, the response object.
next, indicating the next middleware function.
The value of the name parameter.
The name of the parameter.
router.param('user', function (req, res, next, id) {
  // try to get the user details from the User model and attach it to the request object
  User.find(id, function (err, user) {
    if (err) {
      next(err)
    } else if (user) {
      req.user = user
      next()
    } else {
      next(new Error('failed to load user'))
    }
  })
})
Param callback functions are local to the router on which they are defined. They are not inherited by mounted apps or routers. Hence, param callbacks defined on router will be triggered only by route parameters defined on router routes.

A param callback will be called only once in a request-response cycle, even if the parameter is matched in multiple routes.

**Middleware**
Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins.

**Types of Middleware**
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.

**Document middleware** is supported for the following document functions. In document middleware functions, this refers to the document.

validate
save
remove
init (note: init hooks are synchronous)

**Query middleware **is supported for the following Model and Query functions. In query middleware functions, this refers to the query.

count
deleteMany
deleteOne
find
findOne
findOneAndDelete
findOneAndRemove
findOneAndUpdate
remove
update
updateOne
updateMany

**Aggregate middleware** is for MyModel.aggregate(). Aggregate middleware executes when you call exec() on an aggregate object. In aggregate middleware, this refers to the aggregation object.

**aggregate**
Model middleware is supported for the following model functions. In model middleware functions, this refers to the model.

**insertMany**
All middleware types support pre and post hooks. 

**Pre**
Pre middleware functions are executed one after another, when each middleware calls next.

**Post middleware**
post middleware are executed after the hooked method and all of its pre middleware have completed.

**Asynchronous Post Hooks**
If your post hook function takes at least 2 parameters, mongoose will assume the second parameter is a next() function that you will call to trigger the next middleware in the sequence.

**Define Middleware Before Compiling Models**
Calling pre() or post() after compiling a model does not work in Mongoose in general.

**Error Handling Middleware**
Middleware execution normally stops the first time a piece of middleware calls next() with an error. However, there is a special kind of post middleware called "error handling middleware" that executes specifically when an error occurs. Error handling middleware is useful for reporting errors and making error messages more readable.

Error handling middleware is defined as middleware that takes one extra parameter: the 'error' that occurred as the first parameter to the function. Error handling middleware can then transform the error however you want.


## Reading 13 Part 1 Authentication

HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.

Basic access authentication is a method for an HTTP user agent to provide a user name and password when making a request. In basic HTTP authentication, a request contains a header field in the form of Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a single colon :.


Security

The BA mechanism provides no confidentiality protection for the transmitted credentials. They are merely encoded with Base64 in transit, but not encrypted or hashed in any way. Therefore, Basic Authentication is typically used in conjunction with HTTPS to provide confidentiality.

Because the BA field has to be sent in the header of each HTTP request, the web browser needs to cache credentials for a reasonable period of time to avoid constantly prompting the user for their username and password.


Protocol

Server side	
When the server wants the user agent to authenticate itself towards the server, the server must respond appropriately to unauthenticated requests.

To unauthenticated requests, the server should return a response whose header contains a HTTP 401 Unauthorized status and a WWW-Authenticate field.

Client side:
When the user agent wants to send authentication credentials to the server, it may use the Authorization field.

The Authorization field is constructed as follows:
The username and password are combined with a single colon (:). This means that the username itself cannot contain a colon. The resulting string is encoded into an octet sequence. The character set to use for this encoding is by default unspecified, as long as it is compatible with US-ASCII, but the server may suggest use of UTF-8 by sending the charset parameter. 
The resulting string is encoded using a variant of Base64. 
The authorization method and a space (e.g. "Basic ") is then prepended to the encoded string.


## Reading 13 Part 2 Bearer Authorization

What is JSON Web Token?
JSON Web Token (JWT) is an open standard that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

Here are some scenarios where JSON Web Tokens are useful:

Authorization: This is the most common scenario for using JWT. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. Single Sign On is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains.

Information Exchange: JSON Web Tokens are a good way of securely transmitting information between parties. Because JWTs can be signed—for example, using public/private key pairs—you can be sure the senders are who they say they are. Additionally, as the signature is calculated using the header and the payload, you can also verify that the content hasn't been tampered with.

What is the JSON Web Token structure?
In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

Header
Payload
Signature
Therefore, a JWT typically looks like the following.

xxxxx.yyyyy.zzzzz

The header typically consists of two parts: the type of the token, which is JWT, and the signing algorithm being used.

The second part of the token is the payload, which contains the claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.

Registered claims: These are a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. Some of them are: iss (issuer), exp (expiration time), sub (subject), aud (audience), and others.

Public claims: These can be defined at will by those using JWTs. But to avoid collisions they should be defined in the IANA JSON Web Token Registry or be defined as a URI that contains a collision resistant namespace.

Private claims: These are the custom claims created to share information between parties that agree on using them and are neither registered or public claims.

Signature
To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.

How do JSON Web Tokens work?
In authentication, when the user successfully logs in using their credentials, a JSON Web Token will be returned. Since tokens are credentials, great care must be taken to prevent security issues. In general, you should not keep tokens longer than required.

You also should not store sensitive session data in browser storage due to lack of security.


## Reading 14: Access Control

Role-based access control (RBAC)
RBAC is the idea of assigning system access to users based on their role in an organization. It's important to remember that not every employee needs a starring role.

RBAC is nothing more than the idea of assigning system access to users based on their role within an organization. The system needs of a given workforce are analyzed, with users grouped into roles based on common job responsibilities and system access needs. Access is then assigned to each person based strictly on their role assignment. With tight adherence to access requirements established for each role, access management becomes much easier.


With the proper implementation of RBAC, the assignment of access rights becomes systematic and repeatable. Further, it is much easier to audit user rights, and to correct any issues identified.

RBAC may sound intimidating, but it can in reality be easy to implement, and will make the ongoing management of access rights much easier and more secure.


There are some alternatives for/variations of RBAC, including:

Access control lists (ACL) — An ACL is a means of defining access rights by a given user or user group, to a specific object, such as a document.  As a simple example, an ACL could be used to allow users from one department to make changes to a document, while only allowing users from other departments to read the document.

Attribute-based access control (ABAC) — ABAC, sometimes known as policy-based access control, can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted.

Both of these options provide additional granularity of controls beyond the basic concept of RBAC, but can also greatly expand the effort required to create and maintain the necessary permissions.  RBAC arguably offers a more simplified and manageable approach, given that the privileges of a user in a given position are granted with a simple effort, to all others in the same role.  These methods can, however, be used in tandem to increase control.


Three primary rules are defined for RBAC:

Role assignment: A subject can exercise a permission only if the subject has selected or been assigned a role.
Role authorization: A subject's active role must be authorized for the subject. With rule 1 above, this rule ensures that users can take on only roles for which they are authorized.
Permission authorization: A subject can exercise a permission only if the permission is authorized for the subject's active role. With rules 1 and 2, this rule ensures that users can exercise only permissions for which they are authorized.


When defining an RBAC model, the following conventions are useful:

S = Subject = A person or automated agent
R = Role = Job function or title which defines an authority level
P = Permissions = An approval of a mode of access to a resource
SE = Session = A mapping involving S, R and/or P
SA = Subject Assignment
PA = Permission Assignment
RH = Partially ordered Role Hierarchy. RH can also be written: ≥ (The notation: x ≥ y means that x inherits the permissions of y.)
A subject can have multiple roles.
A role can have multiple subjects.
A role can have many permissions.
A permission can be assigned to many roles.
An operation can be assigned to many permissions.
A permission can be assigned to many operations.


## Reading 16 Mongo Aggregation Pipelines:

The aggregation pipeline is a framework for data aggregation modeled on the concept of data processing pipelines. Documents enter a multi-stage pipeline that transforms the documents into aggregated results. For example:

db.orders.aggregate([
   { $match: { status: "A" } },
   { $group: { _id: "$cust_id", total: { $sum: "$amount" } } }
])


First Stage: The $match stage filters the documents by the status field and passes to the next stage those documents that have status equal to "A".

Second Stage: The $group stage groups the documents by the cust_id field to calculate the sum of the amount for each unique cust_id.

**Pipeline**
The MongoDB aggregation pipeline consists of stages. Each stage transforms the documents as they pass through the pipeline. Pipeline stages do not need to produce one output document for every input document; e.g., some stages may generate new documents or filter out documents.

**Pipeline Expressions**
Some pipeline stages take a pipeline expression as the operand. Pipeline expressions specify the transformation to apply to the input documents. Expressions have a document structure and can contain other expression.

Pipeline expressions can only operate on the current document in the pipeline and cannot refer to data from other documents: expression operations provide in-memory transformation of documents.

Generally, expressions are stateless and are only evaluated when seen by the aggregation process with one exception: accumulator expressions.

The accumulators, used in the $group stage, maintain their state (e.g. totals, maximums, minimums, and related data) as documents progress through the pipeline


## Reading 17 CLI with Inquirer:


Commander parses process.argv and gives very easy interface to work with. If you check documentation here at https://github.com/tj/commander.js, there are many flavors using which you can construct a CLI command. For our use case, we are using Command-specific options (https://github.com/tj/commander.js/#command-specific-options) flavor.


const program = require('commander');

// import function to list coffee menu
const list = require('../lib/list');

/*******************************************/

// Print coffee drinks menu
// $ coffee-shop list
// $ coffee-shop ls
program
    .command('list') // sub-command name
    .alias('ls') // alternative sub-command is `al`
    .description('List coffee menu') // command description

    // function to execute when command is uses
    .action(function () {
        list();
    });


// allow commander to parse `process.argv`
program.parse(process.argv);
Inquirer will eliminate implementation of all command arguments from Commander and take responsibility on its own by asking user inputs in interactive questions.

Let’s create a simple Inquirer program to see how it works. Basically, Inquirer accepts a list of questions. A question has name (variable name), description or message to present while asking question, type of question (yes/no or list choice or other) and other data. Let’s modify index.js to implement a simple example.


const inquirer = require('inquirer');
const values = require('../lib/values');

const questions = [
    { type: 'list', name: 'coffeType', message: 'Choose coffee type', choices: values.typesPlain },
    { type: 'list', name: 'sugarLevel', message: 'Choose your sugar level', choices: values.sugarPlain },
    { type: 'confirm', name: 'decaf', message: 'Do you prefer your coffee to be decaf?', default: false },
    { type: 'confirm', name: 'cold', message: 'Do you prefer your coffee to be cold?', default: false },
    { type: 'list', name: 'servedIn', message: 'How do you prefer your coffee to be served in', choices: values.servedIn },
    { type: 'confirm', name: 'stirrer', message: 'Do you prefer your coffee with a stirrer?', default: true },
];

inquirer
    .prompt(questions)
    .then(function (answers) {
        console.log(answers);
    })


## ## Reading 18 Part 1: Event Driven Applications

Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.

All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.

When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision. 

Event-Driven Programming makes use of the following concepts:

An Event Handler is a callback function that will be called when an event is triggered.
A Main Loop listens for event triggers and calls the associated event handler for that event.
To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method. It’s important to note that in the EventEmitter that comes built-in with Node you must pass a reference to the exact function you wish to remove when using the removeListener method. This means wherever you wish to remove the event, you’ll need to make sure the function is able to be referenced from that place in your code. For this reason it is often best to name your event handling functions and declaring them before you register the event listener, as opposed to leaving them anonymous.

Object Oriented Programming + Event-Driven Programming
The last thing I want to touch on here is the combination of the Object Oriented and Event-driven programming paradigms. These two make for a very valuable combination in a wide variety of situations and I think it can be beneficial to understand and conceptualize why.

The Object Oriented approach promotes the idea that all behavior of an individual unit (or object) be handled from code within that unit. Using this approach, applications are built with many different units that all speak to and interact with each other.


## Reading 18 Part 2: Socket.io:

WebSocket is a computer communications protocol, providing full-duplex communication channels over a single TCP connection. 

The WebSocket protocol enables interaction between a web browser (or other client application) and a web server with lower overhead than half-duplex alternatives such as HTTP polling, facilitating real-time data transfer from and to the server. This is made possible by providing a standardized way for the server to send content to the client without being first requested by the client, and allowing messages to be passed back and forth while keeping the connection open. In this way, a two-way ongoing conversation can take place between the client and the server. The communications are done over TCP port number 80 (or 443 in the case of TLS-encrypted connections), which is of benefit for those environments which block non-web Internet connections using a firewall. 

Socket.IO is a JavaScript library for real-time web applications. It enables real-time, bi-directional communication between web clients and servers. It has two parts: a client-side library that runs in the browser, and a server-side library for node.js. Both components have an identical API.

Difference Between WebSocket vs Socket.io
WebSocket :
It is the communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer. When clients trigger the request to the Server it does not close the connection on receiving the response, it rather persists and waits for Client or server to terminate the request.

Key features of WebSocket :
WebSocket helps in real-time communication between the Client and the web server.
This protocol helps in transforming to cross-platform in a real time world between the server and the client.
This also enables the business around the world for real-time web application to enhance and to increase the feasibility.
The major advantage it stands over an HTTP connection that it provides full duplex communication.

WebSocket vs Socket.io

Difference Between WebSocket vs Socket.io
WebSocket :
It is the communication Protocol which provides bidirectional communication between the Client and the Server over a TCP connection, WebSocket remains open all the time so they allow the real-time data transfer. When clients trigger the request to the Server it does not close the connection on receiving the response, it rather persists and waits for Client or server to terminate the request.

Key features of WebSocket :
WebSocket helps in real-time communication between the Client and the web server.
This protocol helps in transforming to cross-platform in a real time world between the server and the client.
This also enables the business around the world for real-time web application to enhance and to increase the feasibility.
The major advantage it stands over an HTTP connection that it provides full duplex communication.
WebSocket protocol schema :
WebSocket protocol schema

Watch our Demo Courses and Videos

Valuation, Hadoop, Excel, Mobile Apps, Web Development & many more.

Why do we need WebSocket:
It provides the full duplex communication which helps in persisting the connection established between the Client and the Web Server.
It also lives up to the standards and provides the accuracy and efficiency stream events to and from with negligible latency.
WebSocket removes the overhead and reduce complexity.
It makes real-time communication effortless and efficient.
Socket.IO:
It is a library which enables real-time and full duplex communication between the Client and the Web servers. It uses the WebSocket protocol to provide the interface. Generally, it is divided into two parts, both WebSocket vs Socket.io are event-driven libraries

Client Side: it is the library that runs inside the browser
Server Side: It is the library for Node.js
Key features of Socket.IO:
It helps in broadcasting to multiple sockets at a time and handles the connection transparently.
It works on all platform, server or device ensuring the equality, reliability, and speed.
It automatically upgrades the requirement to WebSocket if needed.
It is a custom real-time transport protocol implementation on top of other protocols.
It requires both libraries to be used Client side as well as a server-side library.
IO works on work-based events. there are some reserved events which can be accessed using the Socket on server side like Connect, message, Disconnect, Ping and Reconnect.
There are some Client based reserved events like Connect, connect- error, connect-timeout and Reconnect etc.
Why do we need Socket.IO:
I handle all the degradation of your technical alternatives to get full duplex communication in real time.
It also handles the various support level and the inconsistencies from the browser.
It also gives the additional feature room support for basic publish infrastructure and thinks like automatic reconnect.
Currently, AFAIK is the most used one and easier to help with vanilla web sockets.
Head To Head Comparison Between WebSocket vs Socket.io (Infographics)
Below is the top 5 comparison of WebSocket vs Socket.io:WebSockets vs Socket.io Infographics

Key Differences between WebSocket vs socket.io
Both WebSocket vs Socket.io are popular choices in the market; let us discuss some of the major Difference Between WebSocket vs Socket.io:

It provides the Connection over TCP while Socket.io is a library to abstract the WebSocket connections.
WebSocket doesn’t have fallback options while Socket.io supports fallback.
WebSocket is technology while Socket.io is a library for WebSockets.
WebSocket vs Socket.io Comparison Table
Below is the topmost comparison between WebSocket vs Socket.io:

S. No.	WebSocket	Socket.io
1	It is the protocol which is established over the TCP connection	 It is the library to work with WebSocket
2	It provides full duplex communication on TCP connections.	Provides the event-based communication between browser and server.
3	Proxy and load balancer is not supported in WebSocket.	A connection can be established in the presence of proxies and load balancers.
4.	It doesn’t support broadcasting.	It supports broadcasting.
5.	It doesn’t have a fallback option.	It supports fallback options.
Conclusion – WebSocket vs Socket.io
This is all about the WebSocket vs Socket.io. There is not much theoretically to learn about these topics. You have to be practical for that. Basically, WebSocket is a browser inherited technology the more you code the more you will learn.


## Reading 18 Socket.io Namespaces:

Namespaces
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.

Default namespace
We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.

This namespace is identified by io.sockets or simply io:

// the following two will emit to all the sockets connected to `/`
io.sockets.emit('hi', 'everyone');
io.emit('hi', 'everyone'); // short form
Each namespace emits a connection event that receives each Socket instance as a parameter

io.on('connection', function(socket){
  socket.on('disconnect', function(){ });
});
Custom namespaces
To set up a custom namespace, you can call the of function on the server-side:

const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
On the client side, you tell Socket.IO client to connect to that namespace:

const socket = io('/my-namespace');
Important note: The namespace is an implementation detail of the Socket.IO protocol, and is not related to the actual URL of the underlying transport, which defaults to /socket.io/….

Rooms
Within each namespace, you can also define arbitrary channels that sockets can join and leave.

Joining and leaving
You can call join to subscribe the socket to a given channel:

io.on('connection', function(socket){
  socket.join('some room');
});
And then simply use to or in (they are the same) when broadcasting or emitting:

io.to('some room').emit('some event');
To leave a channel you call leave in the same fashion as join.

Default room
Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id.

This makes it easy to broadcast messages to other sockets:

io.on('connection', function(socket){
  socket.on('say to someone', function(id, msg){
    socket.broadcast.to(id).emit('my message', msg);
  });
});
Disconnection
Upon disconnection, sockets leave all the channels they were part of automatically, and no special teardown is needed on your part.

Sending messages from the outside-world
In some cases, you might want to emit events to sockets in Socket.IO namespaces / rooms from outside the context of your Socket.IO processes.

There’s several ways to tackle this problem, like implementing your own channel to send messages into the process.

To facilitate this use case, we created two modules:

socket.io-redis
socket.io-emitter
By implementing the Redis Adapter:

const io = require('socket.io')(3000);
const redis = require('socket.io-redis');
io.adapter(redis({ host: 'localhost', port: 6379 }));
you can then emit messages from any other process to any channel

const io = require('socket.io-emitter')({ host: '127.0.0.1', port: 6379 });
setInterval(function(){
  io.emit('time', new Date);
}, 5000);
Caught a mistake? Edit this page 






























































