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

```js
let john = {
  name: "John",
  sayHi: function() {
alert("Hi buddy!");
  }
};

john.sayHi(); // Hi buddy!
```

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

```js
let str = "Hello";

alert( str.toUpperCase() ); // HELLO
```

Here’s what actually happens in `str.toUpperCase()`:

1. The string `str` is a primitive. So in the moment of accessing its property a special object is created that both knows the value of the string and has useful methods, like `toUpperCase()`.
1. That method runs and returns a new string (shown by `alert`).
1. The special object is destroyed, leaving the primitive `str` alone.

So, primitives can provide methods, but they still remain lightweight.

A number has methods of it’s own, for instance, [toFixed(n)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) rounds the number to the given precision:

```js
let n = 1.23456;

alert( n.toFixed(2) ); // 1.23
```

### Constructors `String/Number/Boolean` are for internal use only

Some languages like Java allow to create “wrapper objects” for primitives explicitly using syntax like **`new`**` Number(1)` or **`new`**` Boolean(false)`.

In JavaScript that’s also possible for historical reasons, but **highly not recommended**. Things will go crazy in many places.

For instance:

```js
alert( typeof 1 ); // "number"

alert( typeof new Number(1) ); // "object"!
```
		
From the other side, using the same functions String/Number/Boolean **without `new`** is a totally sane and useful thing. They convert a value to the corresponding type: to a string, a number, or a boolean (primitive).

This is totally valid:

```js
let num = Number("123"); // convert a string to number
```

### null/undefined have no methods
Special primitives null and undefined are exceptions. They have no corresponding “wrapper objects” and provide no methods. In a sense, they are “the most primitive”.

## Summary
* Primitives except `null` and `undefined` provide many helpful methods. We plan to study those in the next chapters.
* Formally, these methods work via temporary objects, but JavaScript engines are very well tuned to optimize that internally, so they are not expensive to call.

# NUMBERS
All numbers in JavaScript are stored in 64-bit format [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754-1985) also known as “double precision”.

## More ways to write a number
Imagine, we need to write a billion. The obvious way is:

```js
let billion = 1000000000;
```

In JavaScript, we can append the letter `"e"` to the number and specifying the zeroes count:

```js
let billion = 1e9;  // 1 billion, literally: 1 and 9 zeroes

alert( 7.3e9 );  // 7.3 billions (7,300,000,000)
```

In other words, a _negative_ number after `"e"` means a division by 1 with the given number of zeroes:

```js
let ms = 0.000001;

let ms = 1e-6; // six zeroes to the left from 1
```

### Hex, binary and octal numbers
Hexadecimal numbers are widely used in JavaScript: to represent colors, encode characters and for many other things. So there exists a short way to write them: `0x` and then the number.

```js
alert( 0xff ); // 255
alert( 0xFF ); // 255 (the same, case doesn't matter)
```

Binary and octal numeral systems are rarely used, but also supported using `0b` and `0o` prefixes:

```js
let a = 0b11111111; // binary form of 255
let b = 0o377; // octal form of 255

alert( a == b ); // true, the same number 255 at both sides
```

There are only 3 numeral systems with such support. For other numeral systems we should use function `parseInt` (later in this chapter).

## toString(base)

The method num.toString(base) returns a string representation of num in the numeral system with the given base.

```js
let num = 255;

alert( num.toString(16) );  // ff
alert( num.toString(2) );   // 11111111
```

The base can vary from `2` to `36`. By default it’s `10`.

Most often use cases are:

* **base=16** is used for hex colors, character encodings etc, digits can be `0..9` or `A..F`.

* **base=2** is mostly for debugging bitwise operations, digits can be `0` or `1`.

* **base=36** is the maximum, digits can be `0..9` or `A..Z`. The whole latin alphabet is used to represent a number. A funny, but useful case for `36` is when we need to turn a long numeric identifier into something shorter, for example to make a short url. Can simply represent it in the numeral system with base `36`:

```js
alert( 123456..toString(36) ); // 2n9c
```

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

```js
let num = 1.23456;

alert( Math.floor(num * 100) / 100 ); // 1.23456 -> 123.456 -> 123 -> 1.23
```

2. The method [toFixed(n)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed) rounds the number to `n` digits after the point and returns a string representation of the result.

```js
let num = 12.34;
alert( num.toFixed(1) ); // "12.3"
```

The rounding goes to the nearest value, similar to Math.round:

Please note that result of toFixed is a string. If the decimal part is shorter than required, zeroes are appended to its end:

```js
let num = 12.34;
alert( num.toFixed(5) ); // "12.34000", added zeroes to make exactly 5 digits
```

We can convert it to a number using the `unary plus` or a `Number()` call: `+num.toFixed(5)`.

## [Imprecise calculations](https://javascript.info/number#imprecise-calculations)

Internally, a number is represented in 64-bit format IEEE-754. So, there are exactly 64 bits to store a number: 52 of them are used to store the digits, 11 of them store the position of the decimal point (they are zero for integer numbers) and 1 bit for the sign.

There's a number of ways to work around the "precision losses" problem.

1. We can round the result with the help of a method toFixed(n):

```js
let sum1 = 0.1 + 0.2;
alert( sum1.toFixed(2) ); // 0.30 (returns a string)

let sum2 = 0.1 + 0.2;
alert( +sum2.toFixed(2) ); // 0.3 (returns a number)
```

2. We can temporarily turn numbers into integers for the maths and then go back. That would looks like this:

```js
alert( (0.1*10 + 0.2*10) / 10 ); // 0.3
```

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

## [Tasks](https://javascript.info/number#tasks): Numbers (Great ones!!)

# STRING
In JavaScript, the textual data is stored as strings. There is no separate type for a single character.

The internal format for strings is always [UTF-16](https://en.wikipedia.org/wiki/UTF-16), it is not tied to the page encoding.

## Quotes

Strings can be enclosed either with the single, double quotes or in backticks:

```js
let single = 'single-quoted';
let double = "double-quoted";

let backticks = `backticks`;
```

Single and double quotes are essentially the same. Backticks allow to embed any expression into the string, including function calls:

```js
function sum(a, b) {
  return a + b;
}

alert(`1 + 2 = ${sum(1, 2)}.`); // 1 + 2 = 3.
```

Another advantage of using backticks is that they allow a string to span multiple lines:

```js
let guestList = `Guests:
 * John
 * Pete
 * Mary
`;

alert(guestList); // a list of guests, multiple lines
```

Backticks also allow to specify a “template function” before the first backtick, the syntax is: `` func`string` ``. The function `func` is called automatically, receives the string and embedded expressions and can process them. You can read more in the [docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Tagged_template_literals).

## Special characters
| Character | Description |
| -- | -- |
| `\b` | Backspace |
| `\f` | Form feed |
| `\n` | New line |
| `\r` | Carriage return |
| `\t` | Tab |
| `\uNNNN` | A unicode symbol with the hex code `NNNN`, for instance `\u00A9` – is a unicode for the copyright symbol `©`. Must be exactly 4 hex digits. |
| `\u{NNNNNNNN}` | Some rare characters are encoded with two unicode symbols, taking up to 4 bytes. The long unicode requires braces around. |

## String length
The `length` property has the string length:

   alert( `My\n`.length ); // 3

### length is a property
Please note that `str.length` is a numeric property, not a function. There is no need to add brackets after it.

## Accessing characters
To get a character at position `pos`, use square brackets `[pos]` or call the method [str.charAt(pos)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charAt). The first character starts from the zero position:

```js
let str = `Hello`;

// the first character
alert( str[0] ); // H
alert( str.charAt(0) ); // H

// the last character
alert( str[str.length - 1] ); // o
```

The square brackets is a modern way of getting a character, while `charAt` exists mostly for historical reasons.

The only difference between them is that if no character found, `[]` returns `undefined`, and `charAt` returns an empty string:

```js
let str = `Hello`;

alert( str[1000] ); // undefined
alert( str.charAt(1000) ); // '' (an empty string)
```

Also we can iterate over characters using `for..of`:

```js
for(let char of "Hello") {
  alert(char); // H,e,l,l,o (the alert function is called 6 times: alert("H"); alert("e"); alert("l"); .... )
}
```
		
## Strings are immutable

Strings can’t be changed in JavaScript. It is impossible to change a character.

```js
let str = 'Hi';

str[0] = 'h'; // error
alert( str[0] ); // doesn't work
```

The usual workaround is to create a whole new string and assign it to str instead of the old one.

```js
let str = 'Hi';

str = 'h' + str[1];  // replace the string
alert( str ); // hi
```

## Changing the case
Methods [toLowerCase()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase) and [toUpperCase()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase) change the case:

```js
alert( 'toUpperCase'.toUpperCase() ); // TOUPPERCASE
alert( 'toLowerCase'.toLowerCase() ); // TOLOWERCASE
```

Or, if we want a single character lowercased:

```js
alert( 'toUpperCase'[0].toUpperCase() ); // 'T'
```

## Searching for a substring
There are multiple ways to look for a substring in a string

### 1. Using str.indexOf
The first method is [str.indexOf(substr, pos)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf).

It looks for the `substr` in `str`, starting from the given position `pos`, and returns the position where the match was found or `-1` if nothing can be found.

```js
let str = 'Widget with id';

alert( str.indexOf('Widget') ); // 0, because 'Widget' is found at the beginning
alert( str.indexOf('widget') ); // -1, not found, the search is case-sensitive

alert( str.indexOf("id") ); // 1, "id" is found at the position 1 (..idget with id)
```
		
The optional second parameter allows to search starting from the given position.

For instance, the first occurence of "id" is at the position 1. To look for the next occurence, let’s start the search from the position 2:

```js
let str = 'Widget with id';

alert( str.indexOf('id', 2) ) // 12
```

If we’re interested in all occurences, we can run indexOf in a loop. Every new call is made with the position after the previous match:

```js
let str = 'As sly as a fox, as strong as an ox';

let target = 'as'; // let's look for it

let pos = 0;
while (true) {
  let foundPos = str.indexOf(target, pos);
  if (foundPos == -1) break;

  alert( `Found at ${foundPos}` );
  pos = foundPos + 1; // continue the search from the next position
}
```

The same algorithm can be layed out shorter:

```js
let str = "As sly as a fox, as strong as an ox";
let target = "as";

let pos = -1;
while ((pos = str.indexOf(target, pos + 1)) != -1) {
  alert( pos );
}
```

**`str.lastIndexOf(pos)`**

There is also a similar method str.lastIndexOf(pos) that searches from the end of the string to its beginning.

It would list the occurrences in the reverse way.

```js
let str = 'Widget with id';

alert( str.indexOf("id") ); // 1, "id" is found at the position 1 (..idget with id)
alert( str.lastIndexOf("id") ); // 12
```

#### Checking for `-1` when using `indexOf` in the `if` test
There is a slight inconvenience with indexOf in the if test. We can’t put it in the if like this:

```js
let str = "Widget with id";

if (str.indexOf("Widget")) {
alert("We found it"); // doesn't work!
}
```

The `alert` in the example above doesn’t show, because `str.indexOf("Widget")` returns `0` (meaning that it found the match at the starting position). Right, but `if` considers that to be `false`.

So, we should actualy check for `-1`, like that:

```js
let str = "Widget with id";

if (str.indexOf("Widget") != -1) {
alert("We found it"); // works now!
}
```

#### [The bitwise NOT trick](https://javascript.info/string#str-indexof)
Just remember: if `(~str.indexOf(...))` reads as “if found”.

## 2. Using includes, startsWith, endsWith
The more modern method str.includes(substr, pos) returns true/false depending on whether str has substr as its part.

```js
alert( "Midget".includes("id") ); // true
alert( "Midget".includes("id", 3) ); // false, from position 3 there is no "id"
```

The methods str.startsWith and str.endsWith do exactly what they say:

```js
alert( "Widget".startsWith("Wid") ); // true, "Widget" starts with "Wid"
alert( "Widget".endsWith("get") );   // true, "Widget" ends with "get"
```

## Getting a substring
There are 3 methods in JavaScript to get a substring: `substring`, `substr` and `slice`.

### 1. Using `str.slice(start [, end])`
Returns the part of the string from `start` to (but not including) `end`.

```js
let str = "stringify";
alert( str.slice(0,5) ); // 'strin', the substring from 0 to 5 (not including 5)
alert( str.slice(0,1) ); // 's', from 0 to 1, but not including 1, so only character at 0

alert( str.slice(2) ); // ringify, if there is no second argument, slice from the 2nd position till the end
```

Negative values for `start/end` are also possible. They mean the position is counted from the string end:

```js
let str = "stringify";

// start at the 4th position from the right, end at the 1st from the right
alert( str.slice(-4, -1) ); // gif

// start at the 4th position from the right, til the end
alert( str.slice(-4) ); // gify
```

### 2. Using `str.substring(start [, end])`
Returns the part of the string between `start` and `end`.

Almost the same as `slice`, but allows `start` to be greater than `end`.

Negative arguments are (unlike slice) not supported, they are treated as `0`.

### 3. Using `str.substr(start [, length])`
Returns the part of the string from `start`, with the given `length`.

In contrast with the previous methods, this one allows to specify the `length` instead of the ending position:

```js
let str = "stringify";
alert( str.substr(2, 4) ); // ring, from the 2nd position get 4 characters
```

The first argument may be negative, to count from the end:

```js
let str = "stringify";
alert( str.substr(-4, 2) ); // gi, from the 4th position get 2 characters
```

### Which one to choose?
All of them can do the job. Formally, `substr` has a minor drawback: it is described not in the core JavaScript specification, but in Annex B, which covers browser-only features that exist mainly for historical reasons. So, non-browser environments may fail to support it. But in practice it works everywhere.

The author finds himself using `slice` almost all the time.

## [Comparing strings](https://javascript.info/string#comparing-strings) // TODO
As we know from the chapter [Comparisons](https://javascript.info/comparison), strings are compared character-by-character, in the alphabet order.

Although, there are some oddities.

1. A lowercase letter is always greater than the uppercase:

```js
alert( 'a' > 'Z' ); // true
```

2. Letters with diacritical marks are “out of order”:

```js
alert( 'Österreich' > 'Zealand' ); // true
```

To understand what happens, let’s review the internal representation of strings in JavaScript.

All strings are encoded using UTF-16. That is: each character has a corresponding numeric code. There are special methods that allow to get the character for the code and back.

**`str.codePointAt(pos)`**

Returns the code for the character at position `pos`:

```js
 // different case letters have different codes
 alert( "z".codePointAt(0) ); // 122
 alert( "Z".codePointAt(0) ); // 90
```

**`String.fromCodePoint(code)`**

Creates a character by its numeric code

```js
alert( String.fromCodePoint(90) ); // Z
```

The characters are compared by their numeric code. The greater code means that the character is greater. The code for `a` (97) is greater than the code for `Z` (90).

* All lowercase letters go after uppercase letters, their codes are greater.
* Some letters like `Ö` stand apart from the main alphabet. Here, it’s code is greater than anything from `a` to `z`.

### Correct comparisons

The “right” algorithm to do string comparisons is more complex than it may seem. Because alphabets are different for different languages. The same-looking letter may be located differently in different alphabets.

So, the browser needs to know the language to compare.

It provides a special method to compare strings in different languages, following their rules.

The call `str.localeCompare(str2)`:

* Returns `1` if `str` is greater than `str2` according to the language rules.
* Returns `-1` if `str` is less than `str2`.
* Returns `0` if they are equal.

```js
alert( 'Österreich'.localeCompare('Zealand') ); // -1
```

The method actually has two additional arguments specified in the [documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare), that allow to specify the language (by default taken from the environment) and setup additional rules like case sensivity or should "a" and "á" be treated as the same etc.

## Summary
* There are 3 types of quotes. Backticks allow a string to span multiple lines and embed expressions.
* Strings in JavaScript are encoded using UTF-16.
* We can use special characters like `\n` and insert letters by their unicode using `\u....`
* To get a character: use `[]`.
* To get a substring: use `slice` or `substring`.
* To lowercase/uppercase a string: use `toLowerCase/toUpperCase`.
* To look for a substring: use `indexOf`, or `includes/startsWith/endsWith` for simple checks.
* To compare strings according to the language, use `localeCompare`, otherwise they are compared by character codes.

There are several other helpful methods in strings:

* `str.trim()` – removes (“trims”) spaces from the beginning and end of the string.
* `str.repeat(n)` – repeats the string `n` times.
* …and others, see the [manual](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) for details.

Also strings have methods for doing search/replace with regular expressions. But that topic deserves a separate chapter, so we’ll return to that later.

## [Tasks](https://javascript.info/string#tasks): String

# ARRAYS
There exists a special data structure named Array, to store ordered collections.

## Declaration

There are two syntaxes for creating an empty array:

```js
let arr = new Array();
let arr = [];
```

Almost all the time, the second syntax is used. We can supply initial elements in the brackets:

```js
let fruits = ["Apple", "Orange", "Plum"];
```

Array elements are numbered, starting with zero.

We can get an element by its number in square brackets:

```js
let fruits = ["Apple", "Orange", "Plum"];

alert( fruits[0] ); // Apple
```

We can replace an element:

```js
fruits[2] = 'Pear'; // now ["Apple", "Orange", "Pear"]
```

…Or add a new one to the array:

```js
fruits[3] = 'Lemon'; // now ["Apple", "Orange", "Pear", "Lemon"]
```

An array can store elements of any type.

```js
// mix of values
let arr = [ 'Apple', { name: 'John' }, true, function() { alert('hello'); } ];

// get the object at index 1 and then show its name
alert( arr[1].name ); // John

// get the function at index 3 and run it
arr[3](); // hello
```

### Trailing comma
An array, just like an object, may end with a comma:

```js
let fruits = [
  "Apple",
  "Orange",
  "Plum",
];
```

## Methods pop/push, shift/unshift

A **[queue](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))** is one of most common uses of an array. In computer science, this means an ordered collection of elements which supports two operations:

* `push` appends an element to the end.
* `shift` get an element from the beginning, advancing the queue, so that the 2nd element becomes the 1st.

![queue](https://javascript.info/article/array/queue.png)

There’s another use case for arrays – the data structure named [stack](https://en.wikipedia.org/wiki/Stack_(abstract_data_type)).

It supports two operations:

* `push` adds an element to the end.
* `pop` takes an element to the end.

![stack](https://javascript.info/article/array/stack.png)

Arrays in JavaScript can work both as a queue and as a stack. They allow to add/remove elements both to/from the beginning or the end.

In computer science the data structure that allows it is called [deque](https://en.wikipedia.org/wiki/Double-ended_queue).

### Methods that work with the end of the array:

#### `pop`
Extracts the last element of the array and returns it:

#### `push`
Append the element to the end of the array:

### Methods that work with the beginning of the array:

#### `shift`
Extracts the first element of the array and returns it:

#### `unshift`
Add the element to the beginning of the array:

Methods push and unshift can add multiple elements at once:

```js
let fruits = ["Apple"];

fruits.push("Orange", "Peach");
fruits.unshift("Pineapple", "Lemon");

// ["Pineapple", "Lemon", "Apple", "Orange", "Peach"]
alert( fruits );
```
## Internals

An array is a special kind of object. The square brackets used to access a property `arr[0]` actually come from the object syntax. Numbers are used as keys.

They extend objects providing special methods to work with ordered collections of data and also the `length` property. But at the core it’s still an object.

#### The ways to misuse an array:
* Add a non-numeric property like `arr.test = 5`.
* Make holes, like: add `arr[0]` and then `arr[1000]` (and nothing between them).
* Fill the array in the reverse order, like `arr[1000]`, `arr[999]` and so on.

Please think of arrays as special structures to work with the _ordered data_. They provide special methods for that. Arrays are carefully tuned inside JavaScript engines to work with contiguous ordered data, please use them this way. And if you need arbitrary keys, chances are high that you actually require a regular object `{}`.

## Performance

Methods `push/pop` run fast, while `shift/unshift` are slow.

![performance](https://javascript.info/article/array/array-speed.png)

## Loops
### for
One of the oldest ways to cycle array items is the **for** loop over indexes:

```js
let arr = ["Apple", "Orange", "Pear"];

for (let i = 0; i < arr.length; i++) {
  alert( arr[i] );
}
```

### `for..of`
But for arrays there is another form of loop, `for..of`:

```js
let fruits = ["Apple", "Orange", "Plum"];

// iterates over array elements
for(let fruit of fruits) {
  alert( fruit );
}
```

The `for..of` doesn’t give access to the number of the current element, just its value, but in most cases that’s enough. And it’s shorter.

### for..in (don't use this for arrays)
Technically, because arrays are objects, it is also possible to use `for..in`:

But that’s actually a bad idea. There are potential problems with it:

1. The loop `for..in` iterates over all properties, not only the numeric ones.
1. The `for..in` loop is optimized for generic objects, not arrays, and thus is 10-100 times slower. Of course, it’s still very fast. The speedup may matter only in bottlenecks or just irrelevant. But still we should be aware of the difference.

Generally, we shouldn’t use `for..in` for arrays.

## A word about “length”

### lenght is the greatest numeric index plus one
The `length` property automatically updates when we modify the array. To be precise, it is actually not the count of values in the array, but the greatest numeric index plus one.

For instance, a single element with a large index gives a big length:

```js
let fruits = [];
fruits[123] = "Apple";

alert( fruits.length ); // 124
```

### length is writable
Another interesting thing about the `length` property is that it’s writable.

If we increase it manually, nothing interesting happens. But if we decrease it, the array is truncated. The process is irreversible, here’s the example:

```js
let arr = [1, 2, 3, 4, 5];

arr.length = 2; // truncate to 2 elements
alert( arr ); // [1, 2]

arr.length = 5; // return length back
alert( arr[3] ); // undefined: the values do not return
```

So, the simplest way to clear the array is: `arr.length=0`.

## new Array()

There is one more syntax to create an array:

```js
let arr = new Array("Apple", "Pear", "etc");
```

It’s rarely used, because square brackets `[]` are shorter. Also there’s a tricky feature with it.

If `new Array` is called with a single argument which is a number, then it creates an array without items, but with the given _length_.

```js
let arr = new Array(2); // will it create an array of [2] ?

alert( arr[0] ); // undefined! no elements.

alert( arr.length ); // length 2
```

In the code above, new Array(number) has all elements undefined.

## Multidimentional arrays

Arrays can have items that are also arrays. We can use it for multidimentional arrays, to store matrices:

```js
let matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

alert( matrix[1][1] ); // the central element
```

## toString

Arrays have their own implementation of `toString` method that returns a comma-separated list of elements.

```js
let arr = [1, 2, 3];

alert( arr ); // 1,2,3
alert( String(arr) === '1,2,3' ); // true
```

Also, let’s try this:

```js
alert( [] + 1 ); // "1"
alert( [1] + 1 ); // "11"
alert( [1,2] + 1 ); // "1,21"
```

## Summary

Array is a special kind of objects, suited to store and manage ordered data items.

The declaration:

```js
// square brackets (usual)
let arr = [item1, item2...];

// new Array (exceptionally rare)
let arr = new Array(item1, item2...);
```

* The call to `new Array(number)` creates an array with the given length, but without elements.

`Length`

* The `length` property is the array length or, to be precise, its last numeric index plus one. It is auto-adjusted by array methods.

* If we shorten `length` manually, the array is truncated.

We can use an array as a deque with the following operations:

* `push(...items)` adds items to the end.
* `pop()` removes the element from the end and returns it.
* `shift()` removes the element from the beginning and returns it.
* `unshift(...items)` adds items to the beginning.

To loop over the elements of the array:

* `for(let i=0; i<arr.length; i++)` – works fastest, old-browser-compatible.
* `for(let item of arr)` – the modern syntax for items only,
* `for(let i in arr)` – never use.

## [Tasks](https://javascript.info/array#tasks): Array

# ARRAY METHODS

Arrays provide a lot of methods. To make things easier, in this chapter they are split into groups.

## Add/remove items

We already know methods that add and remove items from the beginning or the end:

* `arr.push(...items)` – adds items to the end,
* `arr.pop()` – extracts an item from the end,
* `arr.shift()` – extracts an item from the beginning,
* `arr.unshift(...items)` – adds items to the beginning.

Here are few others.

### [splice](https://javascript.info/array-methods#splice)
The [`arr.splice(str)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice) method is a swiss army knife for arrays. It can do everything: add, remove and insert elements.

The syntax is:

```js
arr.splice(index[, deleteCount, elem1, ..., elemN])
```

It starts from the position `index`: removes `deleteCount` elements and then inserts `elem1, ..., elemN` at their place. Returns the array of removed elements.

### [slice](https://javascript.info/array-methods#slice)

The method [`arr.slice`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice) is much simpler than similar-looking `arr.splice`.

The syntax is:

```js
arr.slice(start, end)
```

It returns a new array where it copies all items start index `"start"` to `"end"` (not including `"end"`). 

### [concat](https://javascript.info/array-methods#concat)

The method [`arr.concat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat) joins the array with other arrays and/or items.

The syntax is:

```js
arr.concat(arg1, arg2...)
```

## Searching in array

### indexOf/lastIndexOf and includes

The methods [arr.indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf), [arr.lastIndexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/lastIndexOf) and [arr.includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes) have the same syntax and do essentially the same as their string counterparts, but operate on items instead of characters:

* `arr.indexOf(item, from)` – looks for `item` starting from index `from`, and returns the index where it was found, otheriwse -1.
* `arr.lastIndexOf(item, from)` – same, but looks from right to left.
* `arr.includes(item, from)` – looks for `item` starting from index `from`, returns `true` if found.

Note that the methods use === comparison. So, if we look for false, it finds exactly false and not the zero.

If we want to check for inclusion, and don’t want to know the exact index, then arr.includes is preferred.

### [find and findIndex](https://javascript.info/array-methods#find-and-findindex)

Imagine we have an array of objects. How do we find an object with the specific condition?

Here the [arr.find](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find) method comes in handy.

The syntax is:

```js
let result = arr.find(function(item, index, array) {
  // should return true if the item is what we are looking for
});
```

For example, we have an array of users, each with the fields `id` and `name`. Let’s find the one with `id == 1`:

```js
let users = [
  {id: 1, name: "John"},
  {id: 2, name: "Pete"},
  {id: 3, name: "Mary"}
];

let user = users.find(item => item.id == 1);

alert(user.name); // John
```

The [arr.findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex) method is essentially the same, but it returns the index where the element was found instead of the element itself.

### [filter](https://javascript.info/array-methods#filter)

The [`arr.filter(fn)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) method creates a new array with all elements that pass the test implemented by the provided function.

```js
let users = [
  {id: 1, name: "John"},
  {id: 2, name: "Pete"},
  {id: 3, name: "Mary"}
];

// returns array of the first two users
let someUsers = users.filter(item => item.id < 3);

alert(someUsers.length); // 2
```

## Transform an array

This section is about the methods transforming or reordering the array.

### map

The [arr.map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) method creates a new array with the results of calling a provided function on every element in the calling array. It is one of the most useful and often used.

The syntax is:

```js
let result = arr.map(function(item, index, array) {
  // returns the new value instead of item
}
```

For instance, here we transform each element into its length:

```js
let lengths = ["Bilbo", "Gandalf", "Nazgul"].map(item => item.length)
alert(lengths); // 5,7,6
```

### [sort(fn)](https://javascript.info/array-methods#sort-fn)
The [sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) method sorts the elements of an array in place and returns the array. The sort is not necessarily stable. The default sort order is according to string Unicode code points.

To use our own sorting order, we need to supply a function of two arguments as the argument of `arr.sort()`.

```js
function compareNumeric(a, b) {
  if (a > b) return 1;
  if (a == b) return 0;
  if (a < b) return -1;
}

let arr = [ 1, 2, 15 ];

arr.sort(compareNumeric);

alert(arr);  // 1, 2, 15
```

#### A comparison function may return any number
Actually, a comparison function is only required to return a positive number to say “greater” and a negative number to say “less”.

That allows to write shorter functions:

```js
let arr = [ 1, 2, 15 ];

arr.sort(function(a, b) { return a - b; });

alert(arr);  // 1, 2, 15
```

#### Arrow functions for the best
Remember Article "function-expression" not found? We can use them here for neater sorting:

```js
arr.sort( (a, b) => a - b );
```

This works exactly the same as the other, longer, version above.

### reverse

The method [`arr.reverse`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse) reverses the order of elements in `arr`.

```js
let arr = [1, 2, 3, 4, 5];
arr.reverse();

alert( arr ); // 5,4,3,2,1
```

### [split and join](https://javascript.info/array-methods#split-and-join)
The [`str.split(delim)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) method splits a String object into an array of strings by separating the string into substrings, using a specified separator string to determine where to make each split.

```js
let names = 'Bilbo, Gandalf, Nazgul';

let arr = names.split(', ');

for (let name of arr) {
  alert( `A message to ${name}.` ); // A message to Bilbo  (and other names)
}
```

#### Split into letters
The call to `split(s)` with an empty `s` would split the string into an array of letters:

```js
let str = "test";

alert( str.split('') ); // t,e,s,t
```

#### join()
The call [`arr.join(str)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) does the reverse to `split`. It creates a string of `arr` items glued by `str` beween them.

```js
let arr = ['Bilbo', 'Gandalf', 'Nazgul'];

let str = arr.join('-');

alert( str ); // Bilbo-Gandalf-Nazgul
```

### [reduce/reduceRight](https://javascript.info/array-methods#reduce-reduceright)

When we need to iterate over an array – we can use `forEach`.

When we need to iterate and return the data for each element – we can use `map`.

The methods [`arr.reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) and [`arr.reduceRight`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduceRight) also belong to that breed, but are a little bit more intricate. They are used to calculate a single value based on the array.

The method `arr.reduceRight` does the same, but goes from right to left.

## Iterate: forEach
The [arr.forEach](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) method allows to run a function for every element of the array.

The syntax:

```js
arr.forEach(function(item, index, array) {
  // ... do something with item
});
```

For instance, this shows each element of the array:

```js
// for each element call alert
["Bilbo", "Gandalf", "Nazgul"].forEach(alert);
```

And this code is more elaborate about their positions in the target array:

```js
["Bilbo", "Gandalf", "Nazgul"].forEach((item, index, array) => {
  alert(`${item} is at index ${index} in ${array}`);
});
```

## Array.isArray
The [`Array.isArray()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray) function determines whether the passed value is an Array.

```js
Array.isArray([1, 2, 3]);  // true
Array.isArray({foo: 123}); // false
Array.isArray('foobar');   // false
Array.isArray(undefined);  // false
```

## Most methods support “[thisArg](https://javascript.info/array-methods#most-methods-support-thisarg)”

Almost all array methods that call functions – like `find`, `filter`, `map`, with a notable exception of `sort`, accept an optional additional parameter `thisArg`.

That parameter is not explained in the sections above, because it’s rarely used. But for completeness we have to cover it.

## Summary
A cheatsheet of array methods:

To add/remove elements:

  * `push(...items)` – adds items to the end,
  * `pop()` – extracts an item from the end,
  * `shift()` – extracts an item from the beginning,
  * `unshift(...items)` – adds items to the beginning.
  * `splice(pos, deleteCount, ...items)` – at index `pos` delete `deleteCount` elements and insert `items`.
  * `slice(start, end)` – creates a new array, copies elements from position `start` till `end` (not inclusive) into it.
  * `concat(...items)` – returns a new array: copies all members of the current one and adds `items` to it. If any of `items` is an array, then its elements are taken.

To search among elements:

  * `indexOf/lastIndexOf(item, pos)` – look for `item` starting from position `pos`, return the index or `-1` if not found.
  * `includes(value)` – returns `true` if the array has `value`, otherwise `false`.
  * `find/filter(func)` – filter elements of through the function, return first/all values that make it return `true`.
  * `findIndex` is like `find`, but returns the index instead of a value.

To transform the array:

  * `map(func)` – creates a new array from results of calling `func` for every element.
  * `sort(func)` – sorts the array in-place, then returns it.
  * `reverse()` – reverses the array in-place, then returns it.
  * `split/join` – convert a string to array and back.
  * `reduce(func, initial)` – calculate a single value over the array by calling `func` for each element and passing an intermediate result between the calls.

To iterate over elements:

  * `forEach(func)` – calls `func` for every element, does not return anything.

Additionally:

  * `Array.isArray(arr)` checks `arr` for being an array.

_Of all these methods only `sort`, `reverse` and `splice` modify the array itself, the other ones only return a value._

These methods are the most used ones, they cover 99% of use cases. But there are few others:

  * `arr.some(fn)/arr.every(fn)` checks the array. The function `fn` is called on each element of the array similar to `map`. If any/all results are `true`, returns `true`, otherwise `false`.

  * [`arr.fill(value, start, end)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill) – fills the array with repeating `value` from index `start` to `end`.

  * `arr.copyWithin(target, start, end)` – copies its elements from position `start` till position `end` into itself, at position `target` (overwrites existing).

For the full list, see the [manual](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

## [Tasks](https://javascript.info/array-methods#tasks): Array Methods

# ITERABLES

[Iterable objects](https://javascript.info/iterable) is a generalization of arrays. That’s a concept that allows to make any object useable in a `for..of` loop.

## Symbol.iterator
We can easily grasp the concept of iterables by making one of our own.

For instance, we have an object, that is not an array, but looks suitable for `for..of`.

Like a `range` object that represents an interval of numbers:

```js
let range = {
  from: 1,
  to: 5
};

// We want the for..of to work:
// for(let num of range) ... num=1,2,3,4,5
```

To make the `range` iterable (and thus let `for..of` work) we need to add a method to the object named `Symbol.iterator` (a special built-in symbol just for that).

- When `for..of` starts, it calls that method (or errors if not found).
- The method must return an *iterator* -- an object with the method `next`.
- When `for..of` wants the next value, it calls `next()` on that object.
- The result of `next()` must have the form `{done: Boolean, value: any}`, where `done=true`  means that the iteration is finished, otherwise `value` must be the new value.

Here's the full implementation for `range`:

```js run
let range = {
  from: 1,
  to: 5
};

// 1. call to for..of initially calls this
range[Symbol.iterator] = function() {

  // 2. ...it returns the iterator:
  return {
    current: this.from,
    last: this.to,      

    // 3. next() is called on each iteration by the for..of loop
    next() {
      // 4. it should return the value as an object {done:.., value :...}
      if (this.current <= this.last) {
        return { done: false, value: this.current++ };
      } else {
        return { done: true };
      }
    }
  };
};

// now it works!
for (let num of range) {
  alert(num); // 1, then 2, 3, 4, 5
}
```

There is an important separation of concerns in this code:

- The `range` itself does not have the `next()` method.
- Instead, another object, a so-called "iterator" is created by the call to `range[Symbol.iterator]()`, and it handles the iteration.

So, the iterator object is separate from the object it iterates over.

## String is iterable

Arrays and strings are most widely used built-in iterables.

For a string, `for..of` loops over its characters:

```js run
for(let char of "test") {
  alert( char ); // t, then e, then s, then t
}
```

## Iterables and array-likes

There are two official terms that look similar, but are very different. Please make sure you understand them well to avoid the confusion.

- *Iterables* are objects that implement the `Symbol.iterator` method, as described above.
- *Array-likes* are objects that have indexes and `length`, so they look like arrays.

Naturally, these properties can combine. For instance, strings are both iterable (`for..of` works on them) and array-like (they have numeric indexes and `length`).

But an iterable may be not array-like. And vice versa an array-like may be not iterable.

For example, the `range` in the example above is iterable, but not array-like, because it does not have indexed properties and `length`.

And here's the object that is array-like, but not iterable:

```js run
let arrayLike = { // has indexes and length => array-like
  0: "Hello",
  1: "World",
  length: 2
};

*!*
// Error (no Symbol.iterator)
for(let item of arrayLike) {}
*/!*
```

What they share in common -- both iterables and array-likes are usually *not arrays*, they don't have `push`, `pop` etc. That's rather inconvenient if we have such an object and want to work with it as with an array.

## Array.from

There's a universal method [Array.from](mdn:js/Array/from) that brings them together. It takes an iterable or array-like value and makes a "real" `Array` from it. Then we can call array methods on it.

For instance:

```js run
let arrayLike = {
  0: "Hello",
  1: "World",
  length: 2
};

*!*
let arr = Array.from(arrayLike); // (*)
*/!*
alert(arr.pop()); // World (method works)
```

`Array.from` at the line `(*)` takes the object, examines it for being an iterable or array-like, then makes a new array and copies there all items.

The same happens for an iterable:

```js
// assuming that range is taken from the example above
let arr = Array.from(range);
alert(arr); // 1,2,3,4,5 (array toString conversion works)
```

The full syntax for `Array.from` allows to provide an optional "mapping" function:
```js
Array.from(obj[, mapFn, thisArg])
```

The second argument `mapFn` should be the function to apply to each element before adding to the array, and `thisArg` allows to set `this` for it.

For instance:

```js
// assuming that range is taken from the example above

// square each number
let arr = Array.from(range, num => num * num);

alert(arr); // 1,4,9,16,25
```

## Summary

Objects that can be used in `for..of` are called *iterable*.

- Technically, iterables must implement the method named `Symbol.iterator`.
    - The result of `obj[Symbol.iterator]` is called an *iterator*. It handles the further iteration process.
    - An iterator must have the method named `next()` that returns an object `{done: Boolean, value: any}`, here `done:true` denotes the iteration end, otherwise the `value` is the next value.
- The `Symbol.iterator` method is called automatically by `for..of`, but we also can do it directly.
- Built-in iterables like strings or arrays, also implement `Symbol.iterator`.
- String iterator knows about surrogate pairs.

Objects that have indexed properties and `length` are called *array-like*. Such objects may also have other properties and methods, but lack built-in methods of arrays.

If we look inside the specification -- we'll see that most built-in methods assume that they work with iterables or array-likes instead of "real" arrays, because that's more abstract.

`Array.from(obj[, mapFn, thisArg])` makes a real `Array` of an iterable or array-like `obj`, and then we can use array methods on it. The optional arguments `mapFn` and `thisArg` allow to apply a function to each item.

# MAP, SET, WEAKMAP AND WEAKSET

Now we know the following complex data structures:

- Objects for storing keyed collections.
- Arrays for storing ordered collections.

But that's not enough for real life. That's why there also exist `Map` and `Set`.

## Map

[Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) is a collection of keyed data items. Just like an `Object`. But the main difference is that `Map` allows keys of any type.

The main methods are:

- `new Map()` -- creates the map.
- `map.set(key, value)` -- stores the value by the key.
- `map.get(key)` -- returns the value by the key.
- `map.has(key)` -- returns `true` if the `key` exists, `false` otherwise.
- `map.delete(key)` -- removes the value by the key.
- `map.clear()` -- clears the map
- `map.size` -- is the current elements count.

For instance:

```js run
let map = new Map();

map.set('1', 'str1');   // a string key
map.set(1, 'num1');     // a numeric key
map.set(true, 'bool1'); // a boolean key

// remember the regular Object? it would convert keys to string
// Map keeps the type, so these two are different:
alert( map.get(1)   ); // 'num1'
alert( map.get('1') ); // 'str1'

alert( map.size ); // 3
```

As we can see, unlike objects, keys are not converted to strings. Any type of key is possible.

**Map can also use objects as keys.**

For instance:
```js run
let john = { name: "John" };

// for every user, let's store his visits count
let visitsCountMap = new Map();

// john is the key for the map
visitsCountMap.set(john, 123);

alert( visitsCountMap.get(john) ); // 123
```

### How `Map` compares keys
To test values for equivalence, `Map` uses the algorithm [SameValueZero](https://tc39.github.io/ecma262/#sec-samevaluezero). It is roughly the same as the strict equality `===`, but the difference is that `NaN` is considered equal to `NaN`. So `NaN` can be used as the key as well.

This algorithm can't be changed or customized.

### Chaining

Every `map.set` call returns the map itself, so we can "chain" the calls:

```js
map.set('1', 'str1')
  .set(1, 'num1')
  .set(true, 'bool1');
```

## Map from Object

When a `Map` is created, we can pass an array (or another iterable) with key-value pairs, like this:

```js
// array of [key, value] pairs
let map = new Map([
  ['1',  'str1'],
  [1,    'num1'],
  [true, 'bool1']
]);
```

There is a built-in method [Object.entries(obj)](mdn:js/Object/entries) that returns the array of key/value pairs for an object exactly in that format.

So we can initialize a map from an object like this:

```js
let map = new Map(Object.entries({
  name: "John",
  age: 30
}));
```

Here, `Object.entries` returns the array of key/value pairs: `[ ["name","John"], ["age", 30] ]`. That's what `Map` needs.

## Iteration over Map

For looping over a `map`, there are 3 methods:

- `map.keys()` -- returns an iterable for keys,
- `map.values()` -- returns an iterable for values,
- `map.entries()` -- returns an iterable for entries `[key, value]`, it's used by default in `for..of`.

For instance:

```js run
let recipeMap = new Map([
  ['cucumber', 500],
  ['tomatoes', 350],
  ['onion',    50]
]);

// iterate over keys (vegetables)
for(let vegetable of recipeMap.keys()) {
  alert(vegetable); // cucumber, tomateos, onion
}

// iterate over values (amounts)
for(let amount of recipeMap.values()) {
  alert(amount); // 500, 350, 50
}

// iterate over [key, value] entries
for(let entry of recipeMap) { // the same as of recipeMap.entries()
  alert(entry); // cucumber,50 (and so on)
}
```

#### The insertion order is used
The iteration goes in the same order as the values were inserted. `Map` preserves this order, unlike a regular `Object`.

#### forEach method
Besides that, `Map` has a built-in `forEach` method, similar to `Array`:

```js
recipeMap.forEach( (value, key, map) => {
  alert(`${key}: ${value}`); // cucumber: 50 etc
});
```

## Set

`Set` -- is a collection of values, where each value may occur only once.

The main methods are:

- `new Set(iterable)` -- creates the set, optionally from an array of values (any iterable will do).
- `set.add(value)` -- adds a value, returns the set itself.
- `set.delete(value)` -- removes the value, returns `true` if `value` existed at the moment of the call, otherwise `false`.
- `set.has(value)` -- returns `true` if the value exists in the set, otherwise `false`.
- `set.clear()` -- removes everything from the set.
- `set.size` -- is the elements count.

For example, we have visitors coming, and we'd like to remember everyone. But repeated visits should not lead to duplicates. A visitor must be "counted" only once.

`Set` is just the right thing for that:

```js run
let set = new Set();

let john = { name: "John" };
let pete = { name: "Pete" };
let mary = { name: "Mary" };

// visits, some users come multiple times
set.add(john);
set.add(pete);
set.add(mary);
set.add(john);
set.add(mary);

// set keeps only unique values
alert( set.size ); // 3

for(let user of set) {
  alert(user.name); // John (then Pete and Mary)
}
```

The alternative to `Set` could be an array of users, and the code to check for duplicates on every insertion using [arr.find](mdn:js/Array/find). But the performance would be much worse, because this method walks through the whole array checking every element. `Set` is much better optimized internally for uniqueness checks.

## Iteration over Set

We can loop over a set either with `for..of` or using `forEach`:

```js run
let set = new Set(["oranges", "apples", "bananas"]);

for(let value of set) alert(value);

// the same with forEach:
set.forEach((value, valueAgain, set) => {
  alert(value);
});
```

Note the funny thing. The `forEach` function in the `Set` has 3 arguments: a value, then *again a value*, and then the target object. Indeed, the same value appears in the arguments twice.

That's made for compatibility with `Map` where `forEach` has three arguments.

The same methods as `Map` has for iterators are also supported:

- `set.keys()` -- returns an iterable object for values,
- `set.values()` -- same as `set.keys`, for compatibility with `Map`,
- `set.entries()` -- returns an iterable object for entries `[value, value]`, exists for compatibility with `Map`.

## WeakMap and WeakSet

**[`WeakMap/WeakSet`](https://javascript.info/map-set-weakmap-weakset#weakmap-and-weakset) does not prevent the object removal from the memory.**

### Let's start with `WeakMap`.

The first difference from `Map` is that its keys must be  objects, not primitive values:

```js run
let weakMap = new WeakMap();

let obj = {};

weakMap.set(obj, "ok"); // works fine (object key)

*!*
weakMap.set("test", "Whoops"); // Error, because "test" is a primitive
*/!*
```

Now, if we use an object as the key in it, and there are no other references to that object -- it will be removed from memory (and from the map) automatically.

```js
let john = { name: "John" };

let weakMap = new WeakMap();
weakMap.set(john, "...");

john = null; // overwrite the reference

// john is removed from memory!
```

Compare it with the regular `Map` example above. Now if `john` only exists as the key of `WeakMap` -- it is to be automatically deleted.

...And `WeakMap` does not support methods `keys()`, `values()`, `entries()`, we can not iterate over it. So there's really no way to receive all keys or values from it.

`WeakMap` has only the following methods:

- `weakMap.get(key)`
- `weakMap.set(key, value)`
- `weakMap.delete(key, value)`
- `weakMap.has(key)`

### `WeakSet` behaves similarly:

- It is analogous to `Set`, but we may only add objects to `WeakSet` (not primitives).
- An object exists in the set while it has reachable from somewhere else.
- Like `Set`, it supports `add`, `has` and `delete`, but not `size`, `keys()` and no iterations.

For instance, we can use it to keep track of whether an item is checked:

```js
let messages = [
    {text: "Hello", from: "John"},
    {text: "How goes?", from: "John"},
    {text: "See you soon", from: "Alice"}
];

// fill it with array elements (3 items)
let unreadSet = new WeakSet(messages);

// we can use unreadSet to see whether a message is unread
alert(unreadSet.has(messages[1])); // true
// remove it from the set after reading
unreadSet.delete(messages[1]); // true

// and when we shift our messages history, the set is cleaned up automatically
messages.shift();
// no need to clean unreadSet, it now has 2 items
// unfortunately, there's no method to get the exact count of items, so can't show it
```

The most notable limitation of `WeakMap` and `WeakSet` is the absence of iterations, and inability to get all current content. That may appear inconvenient, but actually does not prevent `WeakMap/WeakSet` from doing their main job -- be an "additional" storage of data for objects which are stored/managed at another place.

## Summary

- `Map` -- is a a collection of keyed values.

    The differences from a regular `Object`:

    - Any keys, objects can be keys.
    - Iterates in the insertion order.
    - Additional convenient methods, the `size` property.

- `Set` -- is a collection of unique values.

    - Unlike an array, does not allow to reorder elements.
    - Keeps the insertion order.

- `WeakMap` -- a variant of `Map` that allows only objects as keys and removes them once they become unaccessible by other means.

    - It does not support operations on the structure as a whole: no `size`, no `clear()`, no iterations.

- `WeakSet` -- is a variant of `Set` that only stores objects and removes them once they become unaccessible by other means.

    - Also does not support `size/clear()` and iterations.

`WeakMap` and `WeakSet` are used as "secondary" data structures in additional to the "main" object storage. Once the object is removed from the main storage, so it only stays in `WeakMap/WeakSet`, they clean up aumatically.

## [Tasks](https://javascript.info/map-set-weakmap-weakset#tasks): Map, Set, WeakMap and WeakSet

# OBJECT.KEYS, VALUES, ENTRIES
Let's step away from the individual data structures and talk about the iterations over them. 

In the previous chapter we saw methods `map.keys()`, `map.values()`, `map.entries()`.

These methods are generic, there is a common agreement to use them for data structures. If we ever create a data structure of our own, we should implement them too. 

They are supported for:

- `Map`
- `Set`
- `Array` (except `arr.values()`)

Plain objects also support similar methods, but the syntax is a bit different.

## Object.keys, values, entries

For plain objects, the following methods are available:

- [Object.keys(obj)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) -- returns an array of keys.
- [Object.values(obj)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values) -- returns an array of values.
- [Object.entries(obj)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries) -- returns an array of `[key, value]` pairs.

...But please note the distinctions (compared to map for example):

|             | Map              | Object       |
|-------------|------------------|--------------|
| Call syntax | `map.keys()`  | `Object.keys(obj)`, but not `obj.keys()` |
| Returns     | iterable    | "real" Array                     |

Here's an example of using `Object.values` to loop over property values:

```js run
let user = {
  name: "John",
  age: 30
};

// loop over values
for(let value of Object.values(user)) {
  alert(value); // John, then 30
}
```

### Object.keys/values/entries ignore symbolic properties

## [Tasks](https://javascript.info/keys-values-entries#tasks): Object.keys, values, entries

# DESTRUCTURING ASSIGNMENT

The two most used data structures in JavaScript are `Object` and `Array`.

Objects allow to pack many pieces of information into a single entity and arrays allow to store ordered collections. So we can make an object or an array and handle it as a single thing, maybe pass to a function call.

[Destructuring assignment](https://javascript.info/destructuring-assignment) is a special syntax that allows to "unpack" arrays or objects into a bunch of variables, as sometimes they are more convenient. Destructuring also works great with complex functions that have a lot of parameters, default values, and soon we'll see how these are handled too.

## [Array destructuring](https://javascript.info/destructuring-assignment#array-destructuring)

An example of how the array is destructured into variables:

```js
// we have an array with the name and surname
let arr = ["Ilya", "Kantor"]

// destructuring assignment
let [firstName, surname] = arr;

alert(firstName); // Ilya
alert(surname);  // Kantor
```

## [Object destructuring](https://javascript.info/destructuring-assignment#object-destructuring)

The destructuring assignment also works with objects.

The basic syntax is:

```js
let {var1, var2} = {var1:…, var2…}
```

We have an existing object at the right side, that we want to split into variables. To the left side contains a "pattern" for corresponding properties. In the simple case that's a list of variable names in `{...}`.

For instance:

```js run
let options = {
  title: "Menu",
  width: 100,
  height: 200
};

let {title, width, height} = options;

alert(title);  // Menu
alert(width);  // 100
alert(height); // 200
```

Properties `options.title`, `options.width` and `options.height` are assigned to the corresponding variables. The order does not matter, that works too:

```js
// changed the order of properties in let {...}
let {height, width, title} = { title: "Menu", height: 200, width: 100 }
```

## Smart function parameters
We can pass parameters as an object, and the function immediately destructurizes them into variables:

```js run
// we pass object to function
let options = {
  title: "My menu",
  items: ["Item1", "Item2"]
};

// ...and it immediately expands it to variables
function showMenu(*!*{title = "Untitled", width = 200, height = 100, items = []}*/!*) {
  // title, items – taken from options,
  // width, height – defaults used
  alert( title + ' ' + width + ' ' + height ); // My Menu 100 200
  alert( items ); // Item1, Item2
}

showMenu(options);
```

We can also use more complex destructuring with nested objects and colon mappings:

```js run
let options = {
  title: "My menu",
  items: ["Item1", "Item2"]
};

function showMenu({
  title = "Untitled",
  width:w = 100,  // width goes to w
  height:h = 200, // height goes to h
  items: [item1, item2] // items first element goes to item1, second to item2
}) {

  alert( title + ' ' + w + ' ' + h ); // My Menu 100 200
  alert( item1 ); // Item1
  alert( item2 ); // Item2
}

showMenu(options);
```

## Summary

- Destructuring assignment allows to instantly map an object or array into many variables.
- The object syntax:
    ```js
    let {prop : varName = default, ...} = object
    ```

    This means that property `prop` should go into the variable `varName` and, if no such property exists, then `default` value should be used.

- The array syntax:

    ```js
    let [item1 = default, item2, ...rest] = array
    ```

    The first item goes to `item1`, the second goes into `item2`, all the rest makes the array `rest`.

- For more complex cases, the left side must have the same structure as the right one.

# [DATE AND TIME](https://javascript.info/date)
Let's meet a new built-in object: [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date). It stores the date, time and provides methods for date/time management.

## Creation

To create a new `Date` object call `new Date()` with one of the following arguments:

#### `new Date()`
: Without arguments -- create a `Date` object for the current date and time:

```js run
let now = new Date();
alert( now ); // shows current date/time
```

#### `new Date(milliseconds)`
: Create a `Date` object with the time equal to number of milliseconds (1/1000 of a second) passed after the Jan 1st of 1970 UTC+0.

```js run
// 0 means 01.01.1970 UTC+0
let Jan01_1970 = new Date(0);
alert( Jan01_1970 );

// now add 24 hours, get 02.01.1970 UTC+0
let Jan02_1970 = new Date(24 * 3600 * 1000);
alert( Jan02_1970 );
```

The number of milliseconds that has passed since the beginning of 1970 is called a *timestamp*.

#### `new Date(datestring)`
: If there is a single argument, and it's a string, then it is parsed with the `Date.parse` algorithm (see below).

```js run
let date = new Date("2017-01-26");
alert(date); // Thu Jan 26 2017 ...
```

#### `new Date(year, month, date, hours, minutes, seconds, ms)`
: Create the date with the given components in the local time zone. Only two first arguments are obligatory.

Note:

- The `year` must have 4 digits: `2013` is okay, `98` is not.
- The `month` count starts with `0` (Jan), up to `11` (Dec).
- The `date` parameter is actually the day of month, if absent then `1` is assumed.
- If `hours/minutes/seconds/ms` is absent, they are assumed to be equal `0`.

For instance:

```js
new Date(2011, 0, 1, 0, 0, 0, 0); // // 1 Jan 2011, 00:00:00
new Date(2011, 0, 1); // the same, hours etc are 0 by default
```

## [Access date components](https://javascript.info/date#access-date-components)

## [Setting date components](https://javascript.info/date#setting-date-components)

## [Autocorrection](https://javascript.info/date#autocorrection)
The autocorrection is a very handy feature of Date objects. We can set out-of-range values, and it will auto-adjust itself.

```js run
let date = new Date(2013, 0, *!*32*/!*); // 32 Jan 2013 ?!?
alert(date); // ...is 1st Feb 2013!
```



# JSON METHODS, toJSON

## Summary

- JSON is a data format that has its own independent standard and libraries for most programming languages.
- JSON supports plain objects, arrays, strings, numbers, booleans and `null`.
- JavaScript provides methods [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) to serialize into JSON and [JSON.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) to read from JSON.
- Both methods support transformer functions for smart reading/writing.
- If an object has `toJSON`, then it is called by `JSON.stringify`.

## [JSON.stringify](https://javascript.info/json#json-stringify)

The [JSON](http://en.wikipedia.org/wiki/JSON) (JavaScript Object Notation) is a general format to represent values and objects. It is described as in [RFC 4627](http://tools.ietf.org/html/rfc4627) standard. Initially it was made for JavaScript, but many other languages have libraries to handle it as well.  So it's easy to use JSON for data exchange when the client uses JavaScript and the server is written on Ruby/PHP/Java/Whatever.

JavaScript provides methods:

- `JSON.stringify` to convert objects into JSON.
- `JSON.parse` to convert JSON back into an object.

For instance, here we `JSON.stringify` a student:
```js run
let student = {
  name: 'John',
  age: 30,
  isAdmin: false,
  courses: ['html', 'css', 'js'],
  wife: null
};

*!*
let json = JSON.stringify(student);
*/!*

alert(typeof json); // we've got a string!

alert(json);
*!*
/* JSON-encoded object:
{
  "name": "John",
  "age": 30,
  "isAdmin": false,
  "courses": ["html", "css", "js"],
  "wife": null
}
*/
*/!*
```

The method `JSON.stringify(student)` takes the object and converts it into a string.

The resulting `json` string is a called *JSON-encoded* or *serialized* or *stringified* or *marshalled* object. We are ready to send it over the wire or put into plain data store.

Please note that JSON-encoded object has several important differences from the object literal:

- Strings use double quotes. No single quotes or backticks in JSON. So `'John'` becomes `"John"`.
- Object property names are double-quoted also. That's obligatory. So `age:30` becomes `"age":30`.

## Excluding and transforming: [replacer](https://javascript.info/json#excluding-and-transforming-replacer)

The full syntax of `JSON.stringify` is:

```js
let json = JSON.stringify(value[, replacer, space])
```

value
: A value to encode.

replacer
: Array of properties to encode or a mapping function `function(key, value)`.

space
: Amount of space to use for formatting

Most of time, `JSON.stringify` is used with first argument only. But if we need to fine-tune the replacement process, like to filter out circular references, we can use the second argument of `JSON.stringify`.

## Formatting: [spacer](https://javascript.info/json#formatting-spacer)

The third argument of `JSON.stringify(value, replacer, spaces)` is the number of spaces to use for pretty formatting.

## Custom "[toJSON[(https://javascript.info/json#custom-tojson)"

Like `toString` for a string conversion, an object may provide method `toJSON` for to-JSON conversion. `JSON.stringify` automatically calls it if available.

```js run
let room = {
  number: 23,
*!*
  toJSON() {
    return this.number;
  }
*/!*
};

let meetup = {
  title: "Conference",
  room
};

*!*
alert( JSON.stringify(room) ); // 23
*/!*

alert( JSON.stringify(meetup) );
/*
  {
    "title":"Conference",
*!*
    "room": 23
*/!*
  }
*/
```

## [JSON.parse](https://javascript.info/json#json-parse)

To decode a JSON-string, we need another method named [JSON.parse](mdn:js/JSON/parse).

The syntax:
```js
let value = JSON.parse(str[, reviver]);
```

str
: JSON-string to parse.

reviver
: Optional function(key,value) that will be called for each `(key,value)` pair and can transform the value.

## [Using reviver](https://javascript.info/json#using-reviver)


Let's pass to `JSON.parse` the reviving function that returns all values "as is", but `date` will become a `Date`:

```js run
let str = '{"title":"Conference","date":"2017-11-30T12:00:00.000Z"}';

*!*
let meetup = JSON.parse(str, function(key, value) {
  if (key == 'date') return new Date(value);
  return value;
});
*/!*

alert( meetup.date.getDate() ); // now works!
```



