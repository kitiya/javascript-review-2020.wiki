Contents
1. [Variables](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#variables)
1. [Data Types](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#data-types)
1. [Type Conversions](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#type-conversions)
1. [Operators](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#operator)
1. [Comparisons](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#comparisons)
1. [Interaction: alert, prompt, confirm](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#interaction-alert-prompt-confirm)
1. [Conditional Operators: if](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#conditional-operators-if-)
1. [Logical Operators](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#logical-operators)
1. [Loops: while and for](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#loops-while-and-for)
1. [The "switch" Statement](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#the-switch-statement)
1. [Functions](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#functions)
1. [Function Expressions](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#function-expressions)
1. [Arrow Functions, The Basic](https://github.com/kitiya/javascript-review/wiki/02-JS-Fundamentals#arrow-functions)
1. [Javascript Specials](https://javascript.info/javascript-specials)

# [VARIABLES](https://javascript.info/variables)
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

```js
    const COLOR_RED = "#F00";
```

Being a “constant” just means that the value never changes. But there are constants that are known prior to execution (like a hexadecimal value for red), and there are those that are calculated in run-time, during the execution, but do not change after the assignment.

```js
    const pageLoadTime = /* time taken by a webpage to load */;
```

## Var
**var** variables are either function-wide or global, they are visible through blocks.

### The differences between "let" and "var"
* Variables have no block scope, they are visible minimum at the function level.
* Variable declarations are processed at function start.

These differences are actually a bad thing most of time. First, we can’t create block-local variables. And hoisting just creates more space for errors. So, for new scripts var is used exceptionally rarely.

# [DATA TYPES](https://javascript.info/types)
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

## 1. A number
The number type serves both for integer and floating-point numbers.

Besides regular numbers, there are so-called “special numeric values” which also belong to the "number" type: `Infinity`, `-Infinity` and `NaN`.

### Mathematical operations are safe
Doing maths is safe in JavaScript. We can do anything: divide by zero, treat non-numeric strings as numbers, etc.

The script will never stop with a fatal error (“die”). At worst we’ll get NaN as the result.

[More details about Numbers](https://javascript.info/number)

## 2. A string
A string in JavaScript must be quoted.

In JavaScript, there are 3 types of quotes.
1. Double quotes: `"Hello"`.
1. Single quotes: `'Hello'`.
1. Backticks: `` `Hello` ``.

Double and single quotes are “simple” quotes. There’s no difference between them in JavaScript.

Backticks are “extended functionality” quotes. They allow us to embed variables and expressions into a string by wrapping them in `${…}`, for example:

```js
    alert( `the result is ${1 + 2}` ); // the result is 3
```

### There is no character type.
In some languages, there is a special “character” type for a single character. For example, in the C language and in Java it is `char`.

In JavaScript, there is no such type. There’s only one type: `string`. A string may consist of only one character or many of them.

[More details about Strings](https://javascript.info/string)

## 3. A boolean (logical type)
The boolean type has only two values: `true` and `false`.

## 4. The “null” value
In JavaScript null is not a “reference to a non-existing object” or a “null pointer” like in some other languages.

It’s just a special value which has the sense of “nothing”, “empty” or “value unknown”.

```js
    let age = null;
```

## 5. The “undefined” value
The special value undefined stands apart. It makes a type of its own, just like null.

The meaning of undefined is “value is not assigned”.

```js
    let x;
    alert(x); // shows "undefined"
```

Technically, it is possible to assign any variable to undefined:

```js
    let x = 123;
    x = undefined;
    alert(x); // "undefined"
```

But it’s not recommended to do that. Normally, we use null to write an “empty” or an “unknown” value into the variable, and undefined is only used for checks, to see if the variable is assigned or similar.

## 6. Objects
The `object` type is special.

All other types are called “primitive”, because their values can contain only a single thing (be it a string or a number or whatever). In contrast, objects are used to store collections of data and more complex entities.

## 7. Symbols
The `symbol` type is used to create unique identifiers for objects. We have to mention it here for completeness, but it’s better to study them after objects.

## The typeof operator
The typeof operator returns the type of the argument. It’s useful when we want to process values of different types differently, or just want to make a quick check.

It supports two forms of syntax:
1. As an operator: `typeof x`.
1. Function style: `typeof(x)`.

In other words, it works both with the brackets or without them. The result is the same.

The call to `typeof x` returns a string with the type name:

```js
    typeof undefined      // "undefined"
    typeof 0              // "number"
    typeof true           // "boolean"
    typeof "foo"          // "string"
    typeof Symbol("id")   // "symbol"
    typeof Math           // "object"  (1)
    typeof null           // "object"  (2)
    typeof alert          // "function"  (3)
```

The last three lines may need additional explanations:

1. `Math` is a built-in object that provides mathematical operations.
1. The result of `typeof null` is `"object"`. That’s wrong. It is an officially recognized error in typeof, kept for compatibility. Of course, `null` is not an object. It is a special value with a separate type of its own. So, again, that’s an error in the language.
1. The result of `typeof alert` is `"function"`, because `alert` is a function of the language.There’s no special “function” type in the language. Functions belong to the object type. But `typeof` treats them differently. Formally, it’s incorrect, but very convenient in practice.

# [TYPE CONVERSIONS](https://javascript.info/type-conversions)
Most of the time, operators and functions automatically convert a value to the right type. That’s called “**type coercion**”.

For example, alert automatically converts any value to a string to show it. Mathematical operations convert values to numbers.

There are three most widely used type conversions: to string, to number and to boolean.

## [String Conversion](https://javascript.info/type-conversions#string-conversion)
Occurs when we output something, can be performed with String(value). The conversion to string is usually obvious for primitive values.

## [Numeric Conversion](https://javascript.info/type-conversions#numeric-conversion)
Occurs in math operations, can be performed with Number(value).

Explicit conversion is usually required when we read a value from a string-based source like a text form, but we expect a number to be entered.

If the string is not a valid number, the result of such conversion is NaN, for instance:
    
```js
    let age = Number("an arbitrary string instead of a number");
    alert(age); // NaN, conversion failed
```

### [Numeric conversion rules](https://javascript.info/type-conversions#tonumber)
* `undefined`  => `NaN`
* `null` => `0`
* `true` and `false` => `1` and `0`
* `string` => Whitespaces from the start and the end are removed. Then, if the remaining string is empty, the result is `0`. Otherwise, the number is “read” from the string. An error gives `NaN`.

### Addition ‘+’ concatenates strings
Almost all mathematical operations convert values to numbers. With a notable exception of the addition +. If one of the added values is a string, then another one is also converted to a string. Then it concatenates (joins) them:

```js
    alert( 1 + '2' ); // '12' (string to the right)
    alert( '1' + 2 ); // '12' (string to the left)
```

## [Boolean Conversion](https://javascript.info/type-conversions#boolean-conversion)
Occurs in logical operations, or can be performed with Boolean(value).

### The Boolean conversion rule:
* Values that are intuitively “empty”, like `0`, an empty string (`""`), `null`, `undefined` and `NaN` become `false`.
* Other values become `true`.

| Value | Becomes... |
|---|---|
| `0`, an empty string (`""`), `null`, `undefined` and `NaN` | false |
| any other value | true |
| `"0"`, `" "` | true |


### Please note: the string with zero "0" is true
Some languages (namely PHP) treat "0" as false. But in JavaScript a non-empty string is always true.

```js
    alert( Boolean("0") ); // true
    alert( Boolean(" ") ); // spaces, also true (any non-empty string is true)
```

### Notable exceptions
Most of these rules are easy to understand and memorize. The notable exceptions where people usually make mistakes are:

* `undefined` is `NaN` as a number, not 0.
* `"0"` and space-only strings like `" "` are true as a boolean.
* Addition `+`, If one of the added values is a string, then another one is also converted to a string.

## [Tasks - Type Conversions](https://javascript.info/type-conversions#tasks)

# [OPERATOR](https://javascript.info/operators)
## Terms: “unary”, “binary”, “operand”
* **An operand** – is what operators are applied to. For instance in multiplication 5 * 2 there are two operands: the left operand is 5, and the right operand is 2. Sometimes people say “arguments” instead of “operands”.
* **An operator** is **`unary`** if it has a single operand. For example, the unary negation "-" reverses the sign of the number.
* **An operator** is **`binary`** if it has two operands. The same minus exists in the binary form as well.

## Strings concatenation, binary +
Usually the plus operator '+' sums numbers.

But if the binary + is applied to strings, it merges (concatenates) them:

Note that if any of operands is a string, then the other one is converted to a string too.

```js
    alert( '1' + 2 ); // "12"
    alert( 2 + '1' ); // "21"

    alert( 1 + 2 + '4' ); // "34"
```

## Numeric conversion, unary +
The plus + exist in two forms. The binary form that we used above and the unary form.

The unary plus or, in other words, the plus operator + applied to a single value, doesn’t do anything with numbers, but if the operand is not a number, then it is converted into it.

```js
    // Converts non-numbers
    alert( +true ); // 1
    alert( +"" );   // 0
```

It actually does the same as Number(...), but shorter.

[See example about apples + oranges](https://javascript.info/operators#numeric-conversion-unary)

## Operators precedence
There are many operators in JavaScript. Every operator has a corresponding precedence number. The one with the bigger number executes first. If the precedence is the same, the execution order is from left to right.

[The precedence table](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence)

| Precedence | Name | Sign |
| --- | --- | --- |
| 21 | Groupting | ( ... ) |
| ... | ... | ... |
| 18 | Postfix Increment | ++ |
| 18 | Postfix Decrement | -- |
| 17 | unary plus | + |
| 17 | unary negation | - |
| 16 | exponentiation | ** |
| 15 | multiplication | * |
| 15 | division | / |
| 13 | addition | + |
| 13 | subtraction | - |
| ... | ... | ... |
| 3 | assignment | = |

Note that unary operators are higher than corresponding binary ones

## Assignment
Let’s note that an assignment = is also an operator. It is listed in the precedence table with the very low priority of 3.

### It is possible to chain assignments:

```js
    let a, b, c;
    a = b = c = 2 + 2; // a = 4, b = 4, c = 4
```

Chained assignments evaluate from right to left. First the rightmost expression `2+2` is evaluated then assigned to the variables on the left: `c`, `b` and `a`. At the end, all variables share a single value.

### The assignment operator "=" returns a value
```js
    let a = 1;
    let b = 2;

    let c = 3 - (a = b + 1);  // a = 3, c = 0
```

In the example above, the result of `(a = b + 1)` is the value which is assigned to a (that is `3`). It is then used to subtract from `3`.

Funny code, isn’t it? We should understand how it works, because sometimes we can see it in 3rd-party libraries, but shouldn’t write anything like that ourselves. Such tricks definitely don’t make the code clearer and readable.

## Remainder %
The result of a % b is the remainder of the integer division of a by b.

```js
    alert( 5 % 2 ); // 1 is a remainder of 5 divided by 2
    alert( 8 % 3 ); // 2 is a remainder of 8 divided by 3
    alert( 6 % 3 ); // 0 is a remainder of 6 divided by 3
```

## Exponentiation **
The exponentiation operator ** is a recent addition to the language.

```js
    alert( 2 ** 4 ); // 16 (2 * 2 * 2 * 2)
```

The operator works for non-integer numbers of a and b as well, for instance:

```js
    alert( 4 ** (1/2) ); // 2 (power of 1/2 is the same as a square root, that's maths)
    alert( 8 ** (1/3) ); // 2 (power of 1/3 is the same as a cubic root)
```

## Increment/decrement
Increasing or decreasing a number by one is among the most common numerical operations.

Increment/decrement can be applied only to a variable. An attempt to use it on a value like 5++ will give an error.

### Prefix Form vs Postfix Form
Operators ++ and -- can be placed both after and before the variable.

* **Postfix form**: when the operator goes after the variable. `counter++`.
  * If used postfix, then it increments and returns the value **before** incrementing.
* **Prefix form**: when the operator stands before the variable. `++counter`.
  * If used prefix, then it increments and returns the value **after** incrementing.

```js
// Postfix 
var x = 3;
y = x++; // y = 3, x = 4

// Prefix
var a = 2;
b = ++a; // a = 3, b = 3
```

Is there any difference? Yes, but we can only see it if we use the returned value of `++`/`--`.

Let’s clarify. As we know, all operators return a value. Increment/decrement is not an exception here. The prefix form returns the new value, while the postfix form returns the old value (prior to increment/decrement).

To summarize:

If the result of increment/decrement is not used, then there is no difference in which form to use:

```js
    let counter = 0;
    counter++;
    ++counter;
    alert( counter ); // 2, the lines above did the same
```

If we’d like to increase the value and use the result of the operator right now, then we need the prefix form:
```js
    let counter = 0;
    alert( ++counter ); // 1
```

If we’d like to increment, but use the previous value, then we need the postfix form:
```js
    let counter = 0;
    alert( counter++ ); // 0
```

### Increment/decrement among other operators
Operators ++/-- can be used inside an expression as well. Their precedence is higher than most other arithmetical operations.

```js
    let counter = 1;
    alert( 2 * ++counter ); // 4
```

Though technically allowable, such notation usually makes the code less readable. One line does multiple things – not good.

## Bitwise operators
Bitwise operators treat arguments as 32-bit integer numbers and work on the level of their binary representation.

[The list of bitwise operators](https://javascript.info/operators#bitwise-operators)

## Modify-in-place

We often need to apply an operator to a variable and store the new result in it.

```js
    let n = 2;
    n += 5; // now n=7 (same as n = n + 5)
    n *= 2; // now n=14 (same as n = n * 2)

    alert( n ); // 14
```

Short “modify-and-assign” operators exist for all arithmetical and bitwise operators:  `*=`, `/=`, `+=`, `-=` etc.

Such operators have the same precedence as a normal assignment, so they run after most other calculations:

```js
    let n = 2;
    n *= 3 + 5; // n = 16
```

## Comma Operator
The comma operator allows us to evaluate several expressions, dividing them with a comma `','`. Each of them is evaluated, but the result of only the last one is returned.

```js
    let a = (1+2, 3+4); // a = 7
```

Comma operator has very low precedence, lower than `=`, so parentheses are important in the example above.

Sometimes people use it in more complex constructs to put several actions in one line.

```js
    // three operations in one line
    for (a = 1, b = 3, c = a * b; a < 10; a++) {
      ...
    }
```

[Comma examples](https://javascript.info/operators#comma)

### [Tasks - Operators](https://javascript.info/operators#tasks)

# [COMPARISONS](https://javascript.info/comparison)
Many comparison operators we know from maths:
* Greater/less than: `a > b`, `a < b`.
* Greater/less than or equals: `a >= b`, `a <= b`.
* Equality check is written as `a == b`
* Not equals `a != b`.

## Summary
* Comparison operators return a logical value (`true` or `false`).
* Strings are compared letter-by-letter in the “dictionary” order.
* When values of different types are compared, they get converted to numbers (with the exclusion of a strict equality check).
* Values null and undefined equal == each other and do not equal any other value.
* Be careful when using comparisons like > or < with variables that can occasionally be null/undefined. Making a separate check for null/undefined is a good idea.

## String comparison
To see which string is greater than the other, the so-called “dictionary” or “lexicographical” order is used.
    
```js
    alert( 'Z' > 'A' ); // true
    alert( 'Glow' > 'Glee' ); // true
    alert( 'Bee' > 'Be' ); // true
```

### Not a real dictionary, but Unicode order
The comparison algorithm given above is roughly equivalent to the one used in book dictionaries or phone books. But it’s not exactly the same.

For instance, case matters. A capital letter `"A"` is not equal to the lowercase `"a"`. Which one is greater? Actually, the lowercase `"a"` is. Why? Because the lowercase character has a greater index in the internal encoding table (Unicode).

## Comparison of different types
When compared values belong to different types, they are _converted to numbers_.

```js
    alert( '2' > 1 ); // true, string '2' becomes a number 2
    alert( '01' == 1 ); // true, string '01' becomes a number 1
```

For boolean values, `true` becomes `1` and `false` becomes `0`, that’s why:

```js
    alert( true == 1 ); // true
    alert( false == 0 ); // true
```

### A funny consequence
It is possible that at the same time:
* Two values are equal.
* One of them is true as a boolean and the other one is false as a boolean.

For example:

```js
    let a = 0;
    alert( Boolean(a) ); // false

    let b = "0";
    alert( Boolean(b) ); // true

    alert(a == b); // true!
```

From JavaScript’s standpoint that’s quite normal. An equality check converts using the numeric conversion (hence "0" becomes 0), while Boolean conversion uses another set of rules.

## Strict equality
A regular equality check `"=="` has a problem. It cannot differ `0` from `false`:

```js
    alert( 0 == false ); // true
    alert( '' == false ); // true
```

### A strict equality operator `===` checks the equality without type conversion.

```js
    alert( 0 === false ); // false, because the types are different
```

There also exists a “strict non-equality” operator !==, as an analogy for !=.

## Comparison with null and undefined
Let’s see more edge cases.

There’s a non-intuitive behavior when null or undefined are compared with other values.

### For a strict equality check `===`
These values are different, because each of them belong to a separate type of it’s own.

```js
    alert( null === undefined ); // false
```

### For a non-strict check `==`
There’s a special rule. These two are a “sweet couple”: they equal each other (in the sense of ==), but not any other value.

```js
    alert( null == undefined ); // true
```
### For maths and other comparisons `< > <= >=`
Values null/undefined are converted to a number: null becomes 0, while undefined becomes NaN.

### [Strange result: null vs 0](https://javascript.info/comparison#strange-result-null-vs-0)

```js
    alert( null > 0 );  // (1) false
    alert( null == 0 ); // (2) false
    alert( null >= 0 ); // (3) true
```

### [An incomparable undefined](https://javascript.info/comparison#an-incomparable-undefined)
The value undefined shouldn’t participate in comparisons at all:

```js
    alert( undefined > 0 ); // false (1)
    alert( undefined < 0 ); // false (2)
    alert( undefined == 0 ); // false (3)
```

### Evade problems
Treat any comparison with `undefined`/`null` except the strict equality `===` with exceptional care.

Don’t use comparisons `>= > < <=` with a variable which may be `null`/`undefined`, unless you are really sure what you’re doing. If a variable can have such values, then check for them separately.

## [Tasks - Comparisons](https://javascript.info/comparison#tasks)

# [INTERACTION: alert, prompt, confirm](https://javascript.info/alert-prompt-confirm)
There are 3 browser-specific functions to interact with the visitor:

### alert
shows a message.

```js
    alert("Hello");
```
### prompt
shows a message asking the user to input text. It returns the text or, if CANCEL or Esc is clicked, all browsers return `null`.

```js
    let age = prompt('How old are you?', 20);
    alert(`You are ${age} years old!`); // You are 20 years old!
```

### confirm
shows a message and waits for the user to press “OK” or “CANCEL”. It returns `true` for OK and `false` for CANCEL/Esc.

```js
    let isBoss = confirm("Are you the boss?");
    alert( isBoss ); // true if OK is pressed
```

# [CONDITIONAL OPERATORS: IF, '?'](https://javascript.info/ifelse)
## The “if” statement
The “if” statement gets a condition, evaluates it and, if the result is `true`, executes the code.

## Boolean conversion
The if (…) statement evaluates the expression in parentheses and converts it to the boolean type.

Let’s recall the conversion rules from the chapter Type Conversions:
* A number `0`, an empty string `""`, `null`, `undefined` and `NaN` become `false`. Because of that they are called “falsy” values.
* Other values become `true`, so they are called “truthy”.

## Several conditions: “else if”

```js
    let year = prompt('In which year was ECMAScript-2015 specification published?', '');

    if (year < 2017) {
      alert( 'Too early...' );
    } else if (year > 2017) {
      alert( 'Too late' );
    } else {
      alert( 'Exactly!' );
    }
```

## Ternary operator ‘?’
The operator is represented by a question mark `"?"`. The formal term “ternary” means that the operator has three operands. It is actually the one and only operator in JavaScript which has that many.

```js
    let result = condition ? value1 : value2
```

The condition is evaluated, if it’s truthy then value1 is returned, otherwise – value2.

    let accessAllowed = (age > 18) ? true : false;

Note: In the example above it’s possible to evade the question mark operator, because the comparison by itself returns true/false:
 
```js
    // the same
    let accessAllowed = age > 18;
```

### Multiple ‘?’
A sequence of question mark "?" operators allows returning a value that depends on more than one condition.

### Non-traditional use of ‘?’

Sometimes the question mark '?' is used as a replacement for if:

```js
    let company = prompt('Which company created JavaScript?', '');

    (company == 'Netscape') ? alert('Right!') : alert('Wrong.');
```

We don’t assign a result to a variable here. The idea is to execute different code depending on the condition.

It is not recommended to use the question mark operator in this way.

## [Tasks - IfElse](https://javascript.info/ifelse#tasks)

# [LOGICAL OPERATORS](https://javascript.info/logical-operators)
There are three logical operators in JavaScript: || (OR), && (AND), ! (NOT).

Although they are called “logical”, they can be applied to values of any type, not only boolean. The result can also be of any type.

## || (OR)

```js
    result = a || b;
```

If an operand is not boolean, then it’s converted to boolean for the evaluation.

```js
    alert( 1 || 0 );   // true
```

### OR seeks the first truthy value
Given multiple OR’ed values:

```js
    result = value1 || value2 || value3;
```

The OR `"||"` operator does the following:
* Evaluate operands from left to right.
* For each operand, convert it to boolean. If the result is `true`, then stop and return the original value of that operand.
* If all other operands have been assessed (i.e. all were `falsy`), return the last operand.

A value is returned in its original form, without the conversion.

In other words, a chain of OR `"||"` returns the first truthy value or the last one if no such value is found.

For instance:

```js
    alert( 1 || 0 ); // 1 (1 is truthy)
    alert( true || 'no matter what' ); // (true is truthy)

    alert( null || 1 ); // 1 (1 is the first truthy value)
    alert( null || 0 || 1 ); // 1 (the first truthy value)
    alert( undefined || null || 0 ); // 0 (all falsy, returns the last value)
```

[That leads to some interesting usages compared to a “pure, classical, boolean-only OR”.](https://javascript.info/logical-operators#or-seeks-the-first-truthy-value)
1. **Getting the first truthy value from the list of variables or expressions. 
1. **Short-circuit evaluation.**

## && (AND)
Just as for OR, any value is allowed as an operand of AND:

```js
    let hour = 12;
    let minute = 30;

    if (hour == 12 && minute == 30) {
      alert( 'Time is 12:30' );
    }
```

### AND seeks the first falsy value
Given multiple AND’ed values:

```js
    result = value1 && value2 && value3;
```

The AND "&&" operator does the following:
* Evaluate operands from left to right.
* For each operand, convert it to a boolean. If the result is false, stop and return the original value of that operand.
* If all other operands have been assessed (i.e. all were truthy), return the last operand.

In other words, AND returns the first falsy value or the last value if none were found.

The rules above are similar to OR. The difference is that AND returns the first falsy value while OR returns the first truthy one.

Examples:

```js
    // if the first operand is truthy,
    // AND returns the second operand:
    alert( 1 && 0 ); // 0
    alert( 1 && 5 ); // 5

    // if the first operand is falsy,
    // AND returns it. The second operand is ignored
    alert( null && 5 ); // null
    alert( 0 && "no matter what" ); // 0

    // We can also pass several values in a row. See how the first falsy one is returned:
    alert( 1 && 2 && null && 3 ); // null

    // When all values are truthy, the last value is returned:
    alert( 1 && 2 && 3 ); // 3, the last one
```

### AND `&&` executes before OR `||`
The precedence of the AND && operator is higher than OR ||, so it executes before OR.

```js
    // In the code below 1 && 0 is calculated first:
    alert( 5 || 1 && 0 ); // 5
```

Just like OR, the AND `&&` operator can sometimes replace if.

For instance:

```js
    let x = 1;
    (x > 0) && alert( 'Greater than zero!' );
```

The action in the right part of && would execute only if the evaluation reaches it. That is: only if (x > 0) is true.

## ! (NOT)
The operator accepts a single argument and does the following:
1. Converts the operand to boolean type: true/false.
1. Returns an inverse value.

For instance:

```js
    alert( !true ); // false
    alert( !0 ); // true
```

A double NOT !! is sometimes used for converting a value to boolean type:

```js
    alert( !!"non-empty string" ); // true
    alert( !!null ); // false
```

There’s a little more verbose way to do the same thing – a built-in Boolean function:

```js
    alert( Boolean("non-empty string") ); // true
    alert( Boolean(null) ); // false
```

## [Tasks - Logical Operators](https://javascript.info/logical-operators#tasks)

# [LOOPS: WHILE AND FOR](https://javascript.info/while-for)
## Summary
We will cover 3 types of loops:

* `while` – The condition is checked before each iteration.
* `do..while` – The condition is checked after each iteration.
* `for(;;)` – The condition is checked before each iteration, additional settings available.

To make an “infinite” loop, usually the `while(true)` construct is used. Such a loop, just like any other, can be stopped with the `break` directive.

If we don’t want to do anything on the current iteration and would like to forward to the next one, the `continue` directive does it.

`Break/continue` support labels before the loop. A label is the only way for `break/continue` to escape the nesting and go to the outer loop.


## The “while” loop

The `while` loop has the following syntax:

```js
    while (condition) {
      // code
      // so-called "loop body"
    }
```

Any expression or a variable can be a loop condition, not just a comparison. They are evaluated and converted to boolean by `while`.

For instance, the shorter way to write `while (i!=0)` could be `while (i)`:

```js
    let i = 3;
    while (i) { // when i becomes 0, the condition becomes falsy, and the loop stops
      alert( i );
      i--;
    }
```

## The “do…while” loop

The condition check can be moved below the loop body using the `do..while` syntax:

```js
    do {
      // loop body
    } while (condition);
```

This form of syntax is rarely used except when you want the body of the loop to execute **at least once** regardless of the condition being truthy. Usually, the other form is preferred: `while(…) {…}`.

## The “for” loop

```js
    for (let i = 0; i < 3; i++) { // shows 0, then 1, then 2
      alert(i);
    }
```

### Inline variable declaration
Here the “counter” variable `i` is declared right in the loop. That’s called an “inline” variable declaration. Such variables are visible only inside the loop.

```js
    for (let i = 0; i < 3; i++) {
      alert(i); // 0, 1, 2
    }
    alert(i); // error, no such variable
```

### Skipping parts

Any part of `for` can be skipped.

For example, we can omit `begin` if we don’t need to do anything at the loop start.

```js
    let i = 0; // we have i already declared and assigned

    for (; i < 3; i++) { // no need for "begin"
      alert( i ); // 0, 1, 2
    }
```

We can also remove the `step` part:

```js
    let i = 0;

    for (; i < 3;) {
      alert( i );    // got alert(0) infinite times.
    }
```

The loop became identical to `while (i<3)`.

We can actually remove everything, thus creating an infinite loop:

```js
    for (;;) {
      // repeats without limits
    }
```

Please note that the two `for` semicolons `;` must be present, otherwise it would be a syntax error.

## Breaking the loop

Normally the loop exits when the condition becomes falsy.

But we can force the exit at any moment. There’s a special `break` directive for that.

For example, the loop below asks the user for a series of numbers, but “breaks” when no number is entered:

```js
    let sum = 0;

    while (true) {

      let value = +prompt("Enter a number", '');

      if (!value) break; // (*)

      sum += value;

    }
    alert( 'Sum: ' + sum );
```

The `break` directive is activated in the line `(*)` if the user enters an empty line or cancels the input. It stops the loop immediately, passing the control to the first line after the loop. Namely, `alert`.

_The combination “infinite loop + `break` as needed” is great for situations when the condition must be checked not in the beginning/end of the loop, but in the middle, or even in several places of the body._

## Continue to the next iteration

The `continue` directive is a “lighter version” of `break`. It doesn’t stop the whole loop. Instead it stops the current iteration and forces the loop to start a new one (if the condition allows).

We can use it if we’re done on the current iteration and would like to move on to the next.

The loop above uses `continue` to output only odd values:
```js
    for (let i = 0; i < 10; i++) {

        // if true, skip the remaining part of the body
        if (i % 2 == 0) continue;

        alert(i); // 1, then 3, 5, 7, 9
    }
```

### The directive continue helps to decrease nesting level

A loop that shows odd values could look like this:

```js
    for (let i = 0; i < 10; i++) {

      if (i % 2) {
        alert( i );
      }

    }
```

From a technical point of view it’s identical to the example above. Surely, we can just wrap the code in the `if` block instead of `continue`.

But as a side-effect we got one more figure brackets nesting level. If the code inside `if` is longer than a few lines, that may decrease the overall readability.

### No break/continue to the right side of ‘?’

Please note that syntax constructs that are not expressions cannot be used in `'?'`. In particular, directives `break/continue` are disallowed there.

For example, if we take this code:

```js
    if (i > 5) {
      alert(i);
    } else {
      continue;
    }
```

…And rewrite it using a question mark:

```js
    (i > 5) ? alert(i) : continue; // continue not allowed here
```

…Then it stops working. The code like this will give a syntax error:

That’s just another reason not to use a question mark operator `'?'` instead of `if`.

## Labels for break/continue
Sometimes we need to break out from multiple nested loops at once.

For example, in the code below we loop over `i` and `j` prompting for coordinates `(i, j)` from `(0,0)` to `(3,3)`:

```js
    outer: for (let i = 0; i < 3; i++) {

      for (let j = 0; j < 3; j++) {

        let input = prompt(`Value at coords (${i},${j})`, '');

        // if an empty string or canceled, then break out of both loops
        if (!input) break outer; // (*)

        // do something with the value...
      }
    }
    alert('Done!');
```

In the code above break outer looks upwards for the label named outer and breaks out of that loop.

So the control goes straight from `(*)` to `alert('Done!')`.

We can also move the label onto a separate line:

```js
    outer:
    for (let i = 0; i < 3; i++) { ... }
```

The `continue` directive can also be used with a label. In this case the execution jumps to the next iteration of the labeled loop.

### Labels are not a “goto”
Labels do not allow us to jump into an arbitrary place of code.

For example, it is impossible to do this:

```js
    break label;  // jumps to label? No.

    label: for(...)
```

The call to a `break/continue` is only possible from inside the loop, and the label must be somewhere upwards from the directive.

# [THE "SWITCH" STATEMENT](https://javascript.info/switch)
A `switch` statement can replace multiple `if` checks.

It gives a more descriptive way to compare a value with multiple variants.

## The syntax

The `switch` has one or more `case` blocks and an optional default.

```js
    let a = 2 + 2;

    switch (a) {
      case 3:
        alert( 'Too small' );
        break;
      case 4:
        alert( 'Exactly!' );
        break;
      case 5:
        alert( 'Too large' );
        break;
      default:
        alert( "I don't know such values" );
    }
```

**If there is no `break` then the execution continues with the next `case` without any checks.**

### Any expression can be a `switch/case` argument
Both `switch` and `case` allow arbitrary expressions.

```js
    let a = "1";
    let b = 0;

    switch (+a) {
      case b + 1:
        alert("this runs, because +a is 1, exactly equals b+1");
        break;

      default:
        alert("this doesn't run");
    }
```

### Grouping of “case”

Several variants of `case` which share the same code can be grouped.

```js
    let a = 2 + 2;

    switch (a) {
      case 4:
        alert('Right!');
        break;

      case 3:                    // (*) grouped two cases
      case 5:
        alert('Wrong!');
        alert("Why don't you take a math class?");
        break;

      default:
        alert('The result is strange. Really.');
    }
```

### Type matters
Let’s emphasize that the equality check is always strict. The values must be of the same type to match.

```js
   let arg = prompt("Enter a value?")
   switch (arg) {
     case '0':
     case '1':
       alert( 'One or zero' );
       break;

     case '2':
       alert( 'Two' );
       break;

     case 3:
       alert( 'Never executes!' );
       break;
     default:
       alert( 'An unknown value' )
    }
```
* For `0`, `1`, the first `alert` runs.
* For `2` the second `alert` runs.
* But for `3`, the result of the `prompt` is a string `"3"`, which is not strictly equal `===` to the number `3`. So we’ve got a dead code in `case 3`! The `default` variant will execute.

# FUNCTIONS
## Summary

A function declaration looks like this:

```js
    function name(parameters, delimited, by, comma) {
      /* code */
    }
```

* Values passed to a function as parameters are copied to its local variables.
* A function may access outer variables. But it works only from inside out. The code outside of the function doesn’t see its local variables.
* A function can return a value. If it doesn’t then its result is `undefined`.

To make the code clean and easy to understand, it’s recommended to use mainly local variables and parameters in the function, not outer variables.

It is always easier to understand a function which gets parameters, works with them and returns a result than a function which gets no parameters, but modifies outer variables as a side-effect.

Function naming:

* A name should clearly describe what the function does. When we see a function call in the code, a good name instantly gives us an understanding what it does and returns.
* A function is an action, so function names are usually verbal.
* There exist many well-known function prefixes like `create…`, `show…`, `get…`, `check…` and so on. Use them to hint what a function does.

## Function Declaration
The `function` keyword goes first, then goes the _name of the function_, then a list of _parameters_ in the brackets (empty in the example above) and finally the code of the function, also named “_the function body_”.

```js
    function showMessage() {
      alert( 'Hello everyone!' );
    }

    showMessage();
    showMessage();
```

## Local variables

A variable declared inside a function is only visible inside that function.

```js
    function showMessage() {
      let message = "Hello, I'm JavaScript!"; // local variable

      alert( message );
    }

    showMessage(); // Hello, I'm JavaScript!

    alert( message ); // <-- Error! The variable is local to the function
```

## Outer variables

A function can access an outer variable as well, for example:

```js
    let userName = 'John';

    function showMessage() {
      let message = 'Hello, ' + userName;
      alert(message);
    }

    showMessage(); // Hello, John
```

The function has full access to the outer variable. It can modify it as well.

```js
    let userName = 'John';

    function showMessage() {
      userName = "Bob"; // (1) changed the outer variable

      let message = 'Hello, ' + userName;
      alert(message);
    }

    alert( userName ); // John before the function call

    showMessage();

    alert( userName ); // Bob, the value was modified by the function
```

The outer variable is only used if there’s no local one. So an occasional modification may happen if we forget `let`.

If a same-named variable is declared inside the function then it shadows the outer one. For instance, in the code below the function uses the local `userName`. The outer one is ignored:

```js
    let userName = 'John';

    function showMessage() {
      let userName = "Bob"; // declare a local variable

      let message = 'Hello, ' + userName; // Bob
      alert(message);
    }

    // the function will create and use it's own userName
    showMessage();

    alert( userName ); // John, unchanged, the function did not access the outer variable
```

### Global variables
Variables declared outside of any function, such as the outer `userName` in the code above, are called global.

Global variables are visible from any function (unless shadowed by locals).

Usually, a function declares all variables specific to its task, and global variables only store project-level data, so important that it really must be seen from anywhere. **Modern code has few or no globals. Most variables reside in their functions.**

## Parameters

We can pass arbitrary data to functions using parameters (also called function arguments) .

In the example below, the function has two parameters: from and text.

```js
    function showMessage(from, text) { // arguments: `from`, `text`
      alert(from + ': ' + text);
    }

    showMessage('Ann', 'Hello!'); // Ann: Hello! (*)
    showMessage('Ann', "What's up?"); // Ann: What's up? (**)
```

When the function is called in lines `(*)` and `(**)`, the given values are copied to local variables `from` and `text`. Then the function uses them.

Here’s one more example: we have a variable `from` and pass it to the function. Please note: the function changes `from`, but the change is not seen outside, because a function always gets a copy of the value:

```js
    function showMessage(from, text) {

      from = '*' + from + '*'; // make "from" look nicer

      alert( from + ': ' + text );
    }

    let from = "Ann";

    showMessage(from, "Hello"); // *Ann*: Hello

    // the value of "from" is the same, the function modified a local copy
    alert( from ); // Ann
```

## Default values

If a parameter is not provided, then its value becomes `undefined`.

For instance, the aforementioned function `showMessage(from, text)` can be called with a single argument:

```js
    showMessage("Ann");
```

That’s not an error. Such a call would output `"Ann: undefined"`. There’s no `text`, so it’s assumed that `text === undefined`.

If we want to use a “default” `text` in this case, then we can specify it after `=`:

```js
    function showMessage(from, text = "no text given") {
      alert( from + ": " + text );
    }

    showMessage("Ann"); // Ann: no text given
```

Now if the `text` parameter is not passed, it will get the value `"no text given"`

Here `"no text given"` is a string, but it can be a more complex expression, which is only evaluated and assigned if the parameter is missing. So, this is also possible:

```js
    function showMessage(from, text = anotherFunction()) {
      // anotherFunction() only executed if no text given
      // its result becomes the value of text
    }
```

## Returning a value
A function can return a value back into the calling code as the result.

The directive `return` can be in any place of the function. When the execution reaches it, the function stops, and the value is returned to the calling code.

There may be many occurrences of `return` in a single function. For instance:

```js
    function checkAge(age) {
      if (age > 18) {
        return true;
      } else {
        return confirm('Got a permission from the parents?');
      }
    }

    let age = prompt('How old are you?', 18);

    if ( checkAge(age) ) {
      alert( 'Access granted' );
    } else {
      alert( 'Access denied' );
    }
```

It is possible to use `return` without a value. That causes the function to exit immediately.

```js
    function showMovie(age) {
      if ( !checkAge(age) ) {
        return;
      }

      alert( "Showing you the movie" ); // (*)
      // ...
    }
```

In the code above, if `checkAge(age)` returns `false`, then `showMovie` won’t proceed to the `alert`.

### A function with an empty `return` or without it returns `undefined`

If a function does not return a value, it is the same as if it returns `undefined`:

```js
    function doNothing() { /* empty */ }

    alert( doNothing() === undefined ); // true
```

An empty `return` is also the same as `return undefined`:

```js
    function doNothing() {
      return;
    }

    alert( doNothing() === undefined ); // true
```

### Never add a newline between return and the value
For a long expression in `return`, it might be tempting to put it on a separate line, like this:

```js
    return
     (some + long + expression + or + whatever * f(a) + f(b))
```

That doesn’t work, because JavaScript assumes a semicolon after `return`. That’ll work the same as:

```js
    return;
     (some + long + expression + or + whatever * f(a) + f(b))
```

## Naming a function

It is a widespread practice to start a function with a verbal prefix which vaguely describes the action.

For instance, functions that start with "show" usually show something.

Function starting with…

* "get…" – return a value,
* "calc…" – calculate something,
* "create…" – create something,
* "check…" – check something and return a boolean, etc.

Functions are the main building blocks of scripts. Now we’ve covered the basics, so we actually can start creating and using them. But that’s only the beginning of the path. We are going to return to them many times, going more deeply into their advanced features.

## [Tasks - Functions](https://javascript.info/function-basics#tasks)

# FUNCTION EXPRESSIONS
## Summary
* Functions are values. They can be assigned, copied or declared in any place of the code.
* If the function is declared as a separate statement in the main code flow, that’s called a “Function Declaration”.
* If the function is created as a part of an expression, it’s called a “Function Expression”.
* Function Declarations are processed before the code block is executed. They are visible everywhere in the block.
* Function Expressions are created when the execution flow reaches them.

In most cases when we need to declare a function, a Function Declaration is preferable, because it is visible prior to the declaration itself. That gives us more flexibility in code organization, and is usually more readable.

So we should use a Function Expression only when a Function Declaration is not fit for the task. We’ve seen a couple of examples of that in this chapter, and will see more in the future.

Arrow functions are handy for one-liners. They come in two flavors:

1. Without figure brackets: `(...args) => expression` – the right side is an expression: the function evaluates it and returns the result.
1. With figure brackets: `(...args) => { body }` – brackets allow us to write multiple statements inside the function, but we need an explicit return to return something.

## Overview
In JavaScript, a function is not a “magical language structure”, but **a special kind of value**.

The syntax that we used before is called a _Function Declaration_:

```js
    function sayHi() {
      alert( "Hello" );
    }
```

There is another syntax for creating a function that is called a _Function Expression_.

```js
    let sayHi = function() {
      alert( "Hello" );
    };
```

Here, the function is created and assigned to the variable explicitly, like any other value. No matter how the function is defined, it’s just a value stored in the variable `sayHi`.

The meaning of these code samples is the same: "create a function and put it into the variable `sayHi`".

We can even print out that value using `alert`:

```js
    function sayHi() {
      alert( "Hello" );
    }

    alert( sayHi ); // shows the function code
```

Please note that the last line does not run the function, because there are no parentheses after `sayHi`. There are programming languages where any mention of a function name causes its execution, but JavaScript is not like that.

In JavaScript, a function is a value, so we can deal with it as a value. The code above shows its string representation, which is the source code.

It is a special value of course, in the sense that we can call it like `sayHi()`.

But it’s still a value. So we can work with it like with other kinds of values.

We can copy a function to another variable:

```js
    function sayHi() {   // (1) create
      alert( "Hello" );
    }

    let func = sayHi;    // (2) copy

    func(); // Hello     // (3) run the copy (it works)!
    sayHi(); // Hello    //     this still works too (why wouldn't it)
```

Here’s what happens above in detail:

1. The Function Declaration `(1)` creates the function and puts it into the variable named` sayHi`.

1. Line `(2)` copies it into the variable `func`.

1. Please note again: there are no parentheses after `sayHi`. If there were, then `func = sayHi()` would write _the result of the call_ `sayHi()` into `func`, _not the function_ `sayHi` itself.

1. Now the function can be called as both `sayHi()` and `func()`.

### Why there’s a semicolon at the end?
There might be a question, why does Function Expression have a semicolon `;` at the end, and Function Declaration does not:

```js
    function sayHi() {
      // ...
    }

    let sayHi = function() {
      // ...
    };
```

The answer is simple:

* There’s no need for `;` at the end of code blocks and syntax structures that use them like `if { ... }`, `for { }`, `function f { }` etc.
* A Function Expression is used inside the statement: `let sayHi = ...;`, as a value. It’s not a code block. The semicolon `;` is recommended at the end of statements, no matter what is the value. So the semicolon here is not related to the Function Expression itself in any way, it just terminates the statement.

## Callback functions
Let’s look at more examples of passing functions as values and using function expressions.

We’ll write a function `ask(question, yes, no)` with three parameters:

**`question`**
Text of the question

**`yes`**
Function to run if the answer is “Yes”

**`no`**
Function to run if the answer is “No”

The function should ask the `question` and, depending on the user’s answer, call `yes()` or `no()`: [run](https://javascript.info/function-expressions-arrows#callback-functions)

```js
    function ask(question, yes, no) {
      if (confirm(question)) yes()
      else no();
    }

    function showOk() {
      alert( "You agreed." );
    }

    function showCancel() {
      alert( "You canceled the execution." );
    }

    // usage: functions showOk, showCancel are passed as arguments to ask
    ask("Do you agree?", showOk, showCancel);
```

Before we explore how we can write it in a much shorter way, let’s note that in the browser (and on the server-side in some cases) such functions are quite popular.

The major difference between a real-life implementation and the example above is that real-life functions use more complex ways to interact with the user than a simple `confirm`. In the browser, such a function usually draws a nice-looking question window. But that’s another story.

**The arguments of `ask` are called _callback functions_ or just _callbacks_. The idea is that we pass a function and expect it to be “called back” in certain circumstances.**

So, `showOk` becomes the callback for the “yes” answer, and `showCancel` for the “no” answer.

We can use Function Expressions to write the same function much shorter:

```js
    function ask(question, yes, no) {
      if (confirm(question)) yes()
      else no();
    }

    ask(
      "Do you agree?",
      function() { alert("You agreed."); },
      function() { alert("You canceled the execution."); }
    );
```

Here, functions are declared right inside the `ask(...)` call. They have no name, and so are called anonymous. Such functions are not accessible outside of `ask` (because they are not assigned to variables), but that’s just what we want here.

Such code appears in our scripts very naturally, it’s in the spirit of JavaScript.

### A function is a value representing an “action”

Regular values like strings or numbers represent the _data_.

A function can be perceived as an _action_.

We can pass it between variables and run when we want.

## Function Expression vs Function Declaration

Let’s formulate the key differences between Function Declarations and Expressions.

First, the syntax: how to see what is what in the code.

* _Function Declaration_: a function, declared as a separate statement, in the main code flow.
* _Function Expression_: a function, created inside an expression or inside another syntax construct.

The more subtle difference is when a function is created by the JavaScript engine.

**A Function Expression is created when the execution reaches it and is usable from then on.**

Once the execution flow passes to the right side of the assignment `let sum = function…` – here we go, the function is created and can be used (assigned, called etc) from now on.

Function Declarations are different.

**A Function Declaration is usable in the whole script/code block.**

In other words, when JavaScript _prepares_ to run the script or a code block, it first looks for Function Declarations in it and creates the functions. We can think of it as an “initialization stage”.

And after all of the Function Declarations are processed, the execution goes on.

As a result, a function declared as a Function Declaration can be called earlier than it is defined.

```js
    sayHi("John"); // Hello, John

    function sayHi(name) {
      alert( `Hello, ${name}` );
    }
```

The Function Declaration `sayHi` is created when JavaScript is preparing to start the script and is visible everywhere in it.

…If it was a Function Expression, then it wouldn’t work:

```js
    sayHi("John"); // error!

    let sayHi = function(name) {  // (*) no magic any more
      alert( `Hello, ${name}` );
    };
```

Function Expressions are created when the execution reaches them. That would happen only in the line `(*)`. Too late.

### Function Declaration in a block

When a Function Declaration is made within a code block, it is visible everywhere inside that block. But not outside of it.

Sometimes that’s handy to declare a local function only needed in that block alone. But that feature may also cause problems.

For instance, let’s imagine that we need to declare a function `welcome()` depending on the `age` variable that we get in run time. And then we plan to use it some time later.

The code below doesn’t work:

```js
    let age = prompt("What is your age?", 18);

    if (age < 18) {

      function welcome() {
        alert("Hello!");
      }

    } else {

      function welcome() {
        alert("Greetings!");
      }

    }

    welcome(); // Error: welcome is not defined
```

A Function Declaration is only visible inside the code block in which it resides.

We can call it from within the block, but not from outside:

```js
    let age = 16; // take 16 as an example

    if (age < 18) {
      welcome();               // \   (runs)
                               //  |
      function welcome() {     //  |
        alert("Hello!");       //  |  Function Declaration is available
      }                        //  |  everywhere in the block where it's declared
                               //  |
      welcome();               // /   (runs)

    } else {
                               // \
      function welcome() {     //  |
        alert("Greetings!");   //  |  if age=16, the the execution does not go here,
      }                        //  |  so this "welcome" is never created
                               // /
    }

    // Here we're out of figure brackets,
    // so we can not see Function Declarations made inside of them.

    welcome(); // Error: welcome is not defined
```

What can we do to make `welcome` visible outside of `if`?

The correct approach would be to use a Function Expression and assign `welcome` to the variable that is declared outside of `if` and has the proper visibility:

```js
    let age = prompt("What is your age?", 18);

    let welcome;

    if (age < 18) {

      welcome = function() {
        alert("Hello!");
      };

    } else {

      welcome = function() {
        alert("Greetings!");
      };

    }

    welcome(); // ok now
```

Or we could simplify it even further using a question mark operator `?`:

```js
    let age = prompt("What is your age?", 18);

    let welcome = (age < 18) ?
      function() { alert("Hello!"); } :
      function() { alert("Greetings!"); };

    welcome(); // ok now
```

### What to choose: Function Declaration or Function Expression?

As a rule of thumb, when we need to declare a function, the first to consider is Function Declaration syntax, the one we used before. It gives more freedom in how to organize our code, because we can call such functions before they are declared.

It’s also a little bit easier to look up `function f(…) {…}` in the code than `let f = function(…) {…}`. Function Declarations are more “eye-catching”.

…But if a Function Declaration does not suit us for some reason (we’ve seen an example above), then Function Expression should be used.

# Arrow functions
## Summary
Arrow functions are handy for one-liners. They come in two flavors:

1. Without figure brackets: `(...args) => expression` – the right side is an expression: the function evaluates it and returns the result.
1. With figure brackets: `(...args) => { body }` – brackets allow us to write multiple statements inside the function, but we need an explicit return to return something.

There’s one more very simple and concise syntax for creating functions. It’s called “arrow functions”, because it looks like this:

```js
    let func = (arg1, arg2, ...argN) => expression
```

…This creates a function `func` that has arguments `arg1..argN`, evaluates the `expression` on the right side with their use and returns its result.

In other words, it’s roughly the same as:

```js
    let func = function(arg1, arg2, ...argN) {
      return expression;
    }
```

…But much shorter.

Let’s see an example:

```js
    let sum = (a, b) => a + b;

    alert( sum(1, 2) ); // 3
```

Here the arrow function is a shorter form of:

```js
    let sum = function(a, b) {
      return a + b;
    };
```

If we have only one argument, then parentheses can be omitted, making that even shorter:

```js
    // same as
    // let double = function(n) { return n*2 }
    let double = n => n*2;

    alert( double(3) ); // 6
```

If there are no arguments, we can insert empty parentheses:

```js
    let sayHi = () => alert("Hello!");

    sayHi();
```

Arrow functions can be used in the same way as Function Expressions.

For instance, here’s the rewritten example with `welcome()`:

```js
    let age = prompt("What is your age?", 18);

    let welcome = (age < 18) ?
      () => alert('Hello') :
      () => alert("Greetings!");

    welcome(); // ok now
```

The syntax may appear unfamiliar and not very readable at first, but that quickly changes as the eyes get used to the structure.

Arrow functions are very convenient for simple one-line actions, when we’re just too lazy to write many words.

### Multiline arrow functions

The examples above took arguments from the left of `=>` and evaluated the right-side expression with them.

Sometimes we need something a little bit more complex, like multiple expressions or statements. It is also possible, but we should enclose them in figure brackets. Then use a normal `return` within them.

```js
    let sum = (a, b) => {  // the figure bracket opens a multiline function
      let result = a + b;
      return result; // if we use figure brackets, use return to get results
    };

    alert( sum(1, 2) ); // 3
```

## [Tasks: Function expression and arrows](https://javascript.info/function-expressions-arrows#tasks)









