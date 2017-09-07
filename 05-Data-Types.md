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

There are many things one would want to do with a primitive like a string or a number. Could be great to access them as methods.
Primitives must be as fast and lightweight as possible.

The solution looks a little bit awkward, but here it is.

Primitives are still primitive. A single value, as desired.
The language allows to access methods and properties of strings, numbers, booleans and symbols.
When it happens, a special “object wrapper” is created that provides the functionality and then is destroyed.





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