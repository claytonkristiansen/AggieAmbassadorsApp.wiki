# Ruby on Rails
## Here is a brief overview of Ruby on Rails and how we used it in this project

### Ruby Overview

Ruby is an object-oriented (OO) language intended for use in web applications. The emphasis of Ruby is on programming productivity and simplicity. Everything, including primitive data types, are objects in Ruby. Similar to Java, Ruby uses a just-in-time compiler to allow easy use on web browsers. The language itself it optimized to enable adherence to good user interface design.

The philosophy of Ruby is that programmers should be productive, and programming should be fun. The "grammar" of the language is supposed to mimic human language, unlike more conventional languages such as C++, Java, or Python. 

Some useful features of Ruby include*:
- Thoroughly object-oriented with inheritance, mixins and metaclasses
- Dynamic typing and duck typing
- Everything is an expression (even statements) and everything is executed imperatively (even declarations)
- Succinct and flexible syntax[88] that minimizes syntactic noise and serves as a foundation for domain-specific languages
- Dynamic reflection and alteration of objects to facilitate metaprogramming
- Lexical closures, iterators and generators, with a block syntax
- Literal notation for arrays, hashes, regular expressions and symbols
- Embedding code in strings (interpolation)
- Default arguments
- Four levels of variable scope (global, class, instance, and local) denoted by sigils or the lack thereof
- Garbage collection
- First-class continuations
- Strict boolean coercion rules (everything is true except false and nil)
- Exception handling
- Operator overloading
- Built-in support for rational numbers, complex numbers and arbitrary-precision arithmetic
- Custom dispatch behavior (through method_missing and const_missing)
- Native threads and cooperative fibers (fibers are a 1.9/YARV feature)
- Support for Unicode and multiple character encodings.
- Native plug-in API in C
- Interactive Ruby Shell, an interactive command-line interpreter that can be used to test code quickly (REPL)
- Centralized package management through RubyGems
- Implemented on all major platforms
- Large standard library, including modules for YAML, JSON, XML, CGI, OpenSSL, HTTP, FTP, RSS, curses, zlib and Tk
- Just-in-time compilation
###### **This list was an excerpt from this [page](https://en.wikipedia.org/wiki/Ruby_(programming_language)#Semantics_and_philosophy)*

### Rails Overview

Rails is a framework for creating web applications that is built on the principles of MVC (Model, View, Controller), DRY (Do Not Repeat Yourself), and CoC (Convention over Configuration). 

**MVC** means that the codebase is primarily separated into three connected layers:
- The **Models** contain the logic of an application, all the essential data, and high-level classes.
- The **Views** contain the UI representation of the data present in the models. It is what users interact with and see on their screens.
- The **Controllers** connect the models and views, receive user input, and decide how to handle the input.

### How We Used Ruby on Rails

We used ruby for the entire front end and most of the backend of the [AggieAmbassadorsApp](https://github.com/claytonkristiansen/AggieAmbassadorsApp) project. 

Every page has a corresponding view, which in turn is linked to one container and usually a model. The models each define data entities that are matched with corresponding tables in our SQL database. In fact, the Rails framework has tools that keep track of changes to the models and can update the database appropriately. Most information processing is done in containers, as the logic of these are not made accessible to the end user. Stuff like permission level checking, restricting certain pages, searching for large amounts of data, etc. are done in the controllers.
