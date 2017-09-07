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

# STRING

# ARRAYS

# ARRAY METHODS

# ITERABLES

# MAP, SET, WEAKMAP AND WEAKSET

# OBJECT.KEYS, VALUES, ENTRIES

# DESTRUCTURING ASSIGNMENT

# DATE AND TIME

# JSON METHODS, toJSON