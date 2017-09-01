# VARIABLES
We can declare variables to store data. That can be done using `var `or `let `or `const`.

1. [let](https://javascript.info/variables) – is a modern variable declaration. The code must be in strict mode to use `let `in Chrome (V8).
1. [var](https://javascript.info/var) – is an old-school variable declaration. Normally we don’t use it at all, but we’ll cover subtle differences from `let `in the chapter The old "`var`", just in case you need them.
1. [const](https://javascript.info/variables#constants) – is like `let`, but the value of the variable can’t be changed.

## Variable naming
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

## let
Modern JavaScript uses the **let** keyword to declare variables.

## Constants
To declare a constant (unchanging) variable, one can use const instead of let:

### Uppercase constants
Capital-named constants are only used as aliases for “hard-coded” values.

`const COLOR_RED = "#F00";`

Being a “constant” just means that the value never changes. But there are constants that are known prior to execution (like a hexadecimal value for red), and there are those that are calculated in run-time, during the execution, but do not change after the assignment.

`const pageLoadTime = /* time taken by a webpage to load */;`

## Var
**var** variables are either function-wide or global, they are visible through blocks.

### The differences between "let" and "var"
* Variables have no block scope, they are visible minimum at the function level.
* Variable declarations are processed at function start.

These differences are actually a bad thing most of time. First, we can’t create block-local variables. And hoisting just creates more space for errors. So, for new scripts var is used exceptionally rarely.

# DATA TYPES
A variable in JavaScript can contain any data, "**dynamically typed**" . A variable can at one moment be a string and later receive a numeric value:

There are seven basic data types in JavaScript. 
1. `number` for numbers of any kind: integer or floating-point.
1. `string` for strings. A string may have one or more characters, there’s no separate single-character type.
1. `boolean` for `true`/`false`.
1. `null` for unknown values – a standalone type that has a single value null.
1. `undefined` for unassigned values – a standalone type that has a single value undefined.
1. `object` for more complex data structures.
1. `symbol` for unique identifiers.

The `typeof` operator allows us to see which type is stored in the variable.

* Two forms: `typeof x` or `typeof(x)`.
* Returns a string with the name of the type, like `"string"`.
* For `null` returns `"object"` – that’s an error in the language, it’s not an object in fact.

## A number
The number type serves both for integer and floating point numbers.

Besides regular numbers, there are so-called “special numeric values” which also belong to the "number" type: `Infinity`, -`Infinity` and `NaN`.

### Mathematical operations are safe
Doing maths is safe in JavaScript. We can do anything: divide by zero, treat non-numeric strings as numbers, etc.

The script will never stop with a fatal error (“die”). At worst we’ll get NaN as the result.

[More details about Numbers](https://javascript.info/number)

## A string
A string in JavaScript must be quoted.

In JavaScript, there are 3 types of quotes.
1. Double quotes: `"Hello"`.
1. Single quotes: `'Hello'`.
1. Backticks: `` `Hello` ``.

Double and single quotes are “simple” quotes. There’s no difference between them in JavaScript.

Backticks are “extended functionality” quotes. They allow us to embed variables and expressions into a string by wrapping them in `${…}`, for example:

``alert( `the result is ${1 + 2}` ); // the result is 3``

### There is no character type.
In some languages, there is a special “character” type for a single character. For example, in the C language and in Java it is `char`.

In JavaScript, there is no such type. There’s only one type: `string`. A string may consist of only one character or many of them.

[More details about Strings](https://javascript.info/string)

## A boolean (logical type)
The boolean type has only two values: `true` and `false`.

## The “null” value
In JavaScript null is not a “reference to a non-existing object” or a “null pointer” like in some other languages.

It’s just a special value which has the sense of “nothing”, “empty” or “value unknown”.

`let age = null;`

## The “undefined” value
The special value undefined stands apart. It makes a type of its own, just like null.

The meaning of undefined is “value is not assigned”.

    let x;
    alert(x); // shows "undefined"

Technically, it is possible to assign any variable to undefined:

    let x = 123;
    x = undefined;
    alert(x); // "undefined"

But it’s not recommended to do that. Normally, we use null to write an “empty” or an “unknown” value into the variable, and undefined is only used for checks, to see if the variable is assigned or similar.

# TYPE CONVERSIONS

# OPERATOR

# COMPARISONS

