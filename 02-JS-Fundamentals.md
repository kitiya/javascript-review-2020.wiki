## Variables
We can declare variables to store data. That can be done using `var `or `let `or `const`.

1. [let](https://javascript.info/variables) – is a modern variable declaration. The code must be in strict mode to use `let `in Chrome (V8).
1. [var](https://javascript.info/var) – is an old-school variable declaration. Normally we don’t use it at all, but we’ll cover subtle differences from `let `in the chapter The old "`var`", just in case you need them.
1. [const](https://javascript.info/variables#constants) – is like `let`, but the value of the variable can’t be changed.

### Variable naming
There are two limitations for a variable name in JavaScript:
* The name must contain only letters, digits, symbols $ and _.
* The first character must not be a digit.
* **Hyphens** are not allowed in JavaScript. It is reserved for subtractions.

**camelCase** is commonly used. 

**Case matters**: Variables named `apple` and `AppLE` – are two different variables.

**Non-english letters** are allowed, but not recommended

### Reserved names
There is a list of reserved words, which cannot be used as variable names, because they are used by the language itself.

JavaScript **keywords** are used to identify actions to be performed.
For example, the `var` keyword tells the browser to create variables:

[JavaScript Reserved Words](https://www.w3schools.com/js/js_reserved.asp)

### An assignment without use strict
Normally, we need to define a variable before using it. But in the old times, it was technically possible to create a variable by a mere assignment of the value, without `let`. This still works now if we don’t put `use strict`. The behavior is kept for compatibility with old scripts.

### let
Modern JavaScript uses the **let** keyword to declare variables.

### Constants
To declare a constant (unchanging) variable, one can use const instead of let:

### Uppercase constants
Capital-named constants are only used as aliases for “hard-coded” values.

`const COLOR_RED = "#F00";`

Being a “constant” just means that the value never changes. But there are constants that are known prior to execution (like a hexadecimal value for red), and there are those that are calculated in run-time, during the execution, but do not change after the assignment.

`const pageLoadTime = /* time taken by a webpage to load */;`

### The differences between "let" and "var"
* Variables have no block scope, they are visible minimum at the function level.
* Variable declarations are processed at function start.

These differences are actually a bad thing most of time. First, we can’t create block-local variables. And hoisting just creates more space for errors. So, for new scripts var is used exceptionally rarely.

**var** variables are either function-wide or global, they are visible through blocks.

## JavaScript Values
The JavaScript syntax defines two types of values: Fixed values and variable values.

Fixed values are called **literals**. Variable values are called **variables**.


## Character Set
JavaScript uses the **Unicode character set**.

Unicode covers (almost) all the characters, punctuations, and symbols in the world.

## Operators
[JavaScript Assignment Operators](https://www.w3schools.com/js/js_assignment.asp)

***

## JavaScript Output
JavaScript can "display" data in different ways:
* Writing into an HTML element, using **innerHTML**.
* Writing into the HTML output using **document.write()**.
* Writing into an alert box, using **window.alert()**.
* Writing into the browser console, using **console.log()**.
