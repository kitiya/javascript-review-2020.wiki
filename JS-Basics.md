## JavaScript Output
JavaScript can "display" data in different ways:
* Writing into an HTML element, using **innerHTML**.
* Writing into the HTML output using **document.write()**.
* Writing into an alert box, using **window.alert()**.
* Writing into the browser console, using **console.log()**.

## JavaScript Values
The JavaScript syntax defines two types of values: Fixed values and variable values.

Fixed values are called **literals**. Variable values are called **variables**.

## Variables
Modern JavaScript uses the **let** keyword to declare variables.

Three ways of variable declaration:
1. [let](https://javascript.info/variables)
1. const
1. var

### The differences between "let" and "[var](https://javascript.info/var)"
* Variables have no block scope, they are visible minimum at the function level.
* Variable declarations are processed at function start.

These differences are actually a bad thing most of time. First, we can’t create block-local variables. And hoisting just creates more space for errors. So, for new scripts var is used exceptionally rarely.

**var** variables are either function-wide or global, they are visible through blocks.

## Keywords
JavaScript **keywords** are used to identify actions to be performed.
For example, the **var** keyword tells the browser to create variables:

[JavaScript Reserved Words](https://www.w3schools.com/js/js_reserved.asp)

## Identifiers
Identifiers are names.

In JavaScript, identifiers are used to name variables (and keywords, and functions, and labels).

The rules for legal names are much the same in most programming languages.
* In JavaScript, the first character must be a **letter**, or an **underscore (_)**, or a **dollar sign ($)**.
* Subsequent characters may be letters, digits, underscores, or dollar signs.
* **Numbers** are not allowed as the first character.
* **Hyphens** are not allowed in JavaScript. It is reserved for subtractions.
This way JavaScript can easily distinguish identifiers from numbers.

## JavaScript is Case Sensitive

## Character Set
JavaScript uses the **Unicode character set**.

Unicode covers (almost) all the characters, punctuations, and symbols in the world.

## Operators
[JavaScript Assignment Operators](https://www.w3schools.com/js/js_assignment.asp)

## Data Types



