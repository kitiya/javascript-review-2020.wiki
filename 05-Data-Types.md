### Contents
1. [Methods of Primitives](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#methods-of-primitives)
1. [Numbers](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#numbers)
1. [String](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#string)
1. [Arrays](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#arrays)
1. [Array Methods](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#array-methods)
1. [Iterables](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#iterables)
1. [Map, Set, WeakMap and WeakSet](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#map-set-weakmap-and-weakset)
1. [Object.keys, Values, Entries](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#objectkeys-values-entries)
1. [Destructuring Assignment](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#destructuring-assignment)
1. [Date and Time](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#date-and-time)
1. [JSON Methods, toJSON](https://github.com/kitiya/javascript-review/wiki/05-Data-Types#json-methods-tojson)

# METHODS OF PRIMITIVES
JavaScript allows to work with primitives (strings, numbers etc) as if they were objects.

Let’s formulate the key distinction between primitives and objects.

**A primitive**
Is a value of a primitive type. There are 6 primitive types: `string`, `number`, `boolean`, `symbol`, `null` and `undefined`.

**An object**
Is capable of storing multiple values as properties. Can be created with `{}`, for instance: `{name: "John", age: 30}`. There are other kinds of objects in JavaScript, e.g. functions are objects.

One of the best things about objects is that we can store a function as one of properties:

    let john = {
      name: "John",
      sayHi: function() {
        alert("Hi buddy!");
      }
    };

    john.sayHi(); // Hi buddy!

## A primitive as an object
Here’s the paradox faced by the creator of JavaScript:

* There are many things one would want to do with a primitive like a string or a number. Could be great to access them as methods.
* Primitives must be as fast and lightweight as possible.

The solution looks a little bit awkward, but here it is.

1. Primitives are still primitive. A single value, as desired.
1. The language allows to access methods and properties of strings, numbers, booleans and symbols.
1. When it happens, a special “object wrapper” is created that provides the functionality and then is destroyed.

The “object wrappers” are different for each primitive type and are named specifically: `String`, `Number`, `Boolean` and `Symbol`. Thus they provide different sets of methods.

For instance, there exists a method [str.toUpperCase()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase) that returns the capitalized string.

Here’s how it works:

    let str = "Hello";

    alert( str.toUpperCase() ); // HELLO

Here’s what actually happens in `str.toUpperCase()`:

1. The string `str` is a primitive. So in the moment of accessing its property a special object is created that both knows the value of the string and has useful methods, like `toUpperCase()`.
1. That method runs and returns a new string (shown by `alert`).
1. The special object is destroyed, leaving the primitive `str` alone.

So, primitives can provide methods, but they still remain lightweight.

A number has methods of it’s own, for instance, [toFixed(n)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) rounds the number to the given precision:

    let n = 1.23456;

    alert( n.toFixed(2) ); // 1.23

### Constructors `String/Number/Boolean` are for internal use only

Some languages like Java allow to create “wrapper objects” for primitives explicitly using syntax like **`new`**` Number(1)` or **`new`**` Boolean(false)`.

In JavaScript that’s also possible for historical reasons, but **highly not recommended**. Things will go crazy in many places.

For instance:

    alert( typeof 1 ); // "number"

    alert( typeof new Number(1) ); // "object"!

From the other side, using the same functions String/Number/Boolean **without `new`** is a totally sane and useful thing. They convert a value to the corresponding type: to a string, a number, or a boolean (primitive).

This is totally valid:

    let num = Number("123"); // convert a string to number

### null/undefined have no methods
Special primitives null and undefined are exceptions. They have no corresponding “wrapper objects” and provide no methods. In a sense, they are “the most primitive”.

## Summary
* Primitives except `null` and `undefined` provide many helpful methods. We plan to study those in the next chapters.
* Formally, these methods work via temporary objects, but JavaScript engines are very well tuned to optimize that internally, so they are not expensive to call.

# NUMBERS
All numbers in JavaScript are stored in 64-bit format [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754-1985) also known as “double precision”.

## More ways to write a number
Imagine, we need to write a billion. The obvious way is:

    let billion = 1000000000;

In JavaScript, we can append the letter `"e"` to the number and specifying the zeroes count:

    let billion = 1e9;  // 1 billion, literally: 1 and 9 zeroes

    alert( 7.3e9 );  // 7.3 billions (7,300,000,000)

In other words, a _negative_ number after `"e"` means a division by 1 with the given number of zeroes:

    let ms = 0.000001;

    let ms = 1e-6; // six zeroes to the left from 1

### Hex, binary and octal numbers
Hexadecimal numbers are widely used in JavaScript: to represent colors, encode characters and for many other things. So there exists a short way to write them: `0x` and then the number.

    alert( 0xff ); // 255
    alert( 0xFF ); // 255 (the same, case doesn't matter)

Binary and octal numeral systems are rarely used, but also supported using `0b` and `0o` prefixes:

    let a = 0b11111111; // binary form of 255
    let b = 0o377; // octal form of 255

    alert( a == b ); // true, the same number 255 at both sides

There are only 3 numeral systems with such support. For other numeral systems we should use function `parseInt` (later in this chapter).

## toString(base)

The method num.toString(base) returns a string representation of num in the numeral system with the given base.

    let num = 255;

    alert( num.toString(16) );  // ff
    alert( num.toString(2) );   // 11111111

The base can vary from `2` to `36`. By default it’s `10`.

Most often use cases are:

* **base=16** is used for hex colors, character encodings etc, digits can be `0..9` or `A..F`.

* **base=2** is mostly for debugging bitwise operations, digits can be `0` or `1`.

* **base=36** is the maximum, digits can be `0..9` or `A..Z`. The whole latin alphabet is used to represent a number. A funny, but useful case for `36` is when we need to turn a long numeric identifier into something shorter, for example to make a short url. Can simply represent it in the numeral system with base `36`:

    alert( 123456..toString(36) ); // 2n9c

### Two dots to call a method
Please note that two dots in `123456..toString(36)` is not a typo. If we want to call a method directly on a number, like toString in the example above, then we need to place two dots `..` after it.

If we placed a single dot: `123456.toString(36)`, then there would be an error, because JavaScript syntax implies the decimal part after the first dot. And if we place one more dot, then JavaScript knows that the decimal part is empty and now goes the method.

Also could write `(123456).toString(36)`.

## Rounding

There are following built-in functions for rounding:

* `Math.floor`
* `Math.ceil`
* `Math.round`
* `Math.trunc` (not supported by Internet Explorer)

Here’s the table to summarize the differences between them:

| Original | Math.floor() | Math.ceil() | Math.round() | Math.trunc() |
| -- | -- | -- | -- | -- |
| 3.1 | 3 | 4 | 3 | 3 |
| 3.6 | 3 | 4 | 4 | 3 |
| -1.1 | -2 | -1 | -1 | -1 |
| -1.6 | -2 | -1 | -2 | -1 |

These functions cover all possible ways to deal with the decimal part as a whole. 

But what if we’d like to round the number to n-th digit after the point?

For instance, we have 1.2345 and want to round it to 2 digits, getting only 1.23.

There are two ways to do so.

1. Multiply-and-divide.

    let num = 1.23456;

    alert( Math.floor(num * 100) / 100 ); // 1.23456 -> 123.456 -> 123 -> 1.23

2. The method [toFixed(n)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) rounds the number to `n` digits after the point and returns a string representation of the result.

    let num = 12.34;
    alert( num.toFixed(1) ); // "12.3"

The rounding goes to the nearest value, similar to Math.round:

Please note that result of toFixed is a string. If the decimal part is shorter than required, zeroes are appended to its end:

    let num = 12.34;
    alert( num.toFixed(5) ); // "12.34000", added zeroes to make exactly 5 digits

We can convert it to a number using the `unary plus` or a `Number()` call: `+num.toFixed(5)`.

## [Imprecise calculations](https://javascript.info/number#imprecise-calculations)

Internally, a number is represented in 64-bit format IEEE-754. So, there are exactly 64 bits to store a number: 52 of them are used to store the digits, 11 of them store the position of the decimal point (they are zero for integer numbers) and 1 bit for the sign.

There's a number of ways to work around the "precision losses" problem.

1. We can round the result with the help of a method toFixed(n):

    let sum1 = 0.1 + 0.2;
    alert( sum1.toFixed(2) ); // 0.30 (returns a string)

    let sum2 = 0.1 + 0.2;
    alert( +sum2.toFixed(2) ); // 0.3 (returns a number)

2. We can temporarily turn numbers into integers for the maths and then go back. That would looks like this:

    alert( (0.1*10 + 0.2*10) / 10 ); // 0.3

It works, because when we get 0.1*10 = 1 and 0.2 * 10 = 2 then both numbers are integers, there’s no precision loss for them.

## [Tests: isFinite and isNaN](https://javascript.info/number#tests-isfinite-and-isnan)

## [parseInt and parseFloat](https://javascript.info/number#parseint-and-parsefloat)

## [Other math functions](https://javascript.info/number#other-math-functions)

## Summary

To write big numbers:

* Append `"e"` with the zeroes count to the number. Like: `123e6` is `123` with 6 zeroes.
* A negative number after `"e"` causes the number to be divided by 1 with given zeroes. That’s for one-millionth or such.

For different numeral systems:

* Can write numbers directly in hex (`0x`), octal (`0o`) and binary (`0b`) systems
* `parseInt(str, base)` parses an integer from any numeral system with base: `2 ≤ base ≤ 36`.
* `num.toString(base)` converts a number to a string in the numeral system with the given `base`.

For converting values like `12pt` and `100px` to a number:

* Use `parseInt/parseFloat` for the “soft” conversion, which reads a number from a string until it can.

For fractions:

* Round using `Math.floor`, `Math.ceil`, `Math.trunc`, `Math.round` or `num.toFixed(precision)`.
* Remember about the loss of precision when working with fractions.

More mathematical functions:

* See the [Math](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math) object when you need them. The library is very small, but can cover basic needs.








# STRING

# ARRAYS

# ARRAY METHODS

# ITERABLES

# MAP, SET, WEAKMAP AND WEAKSET

# OBJECT.KEYS, VALUES, ENTRIES

# DESTRUCTURING ASSIGNMENT

# DATE AND TIME

# JSON METHODS, toJSON