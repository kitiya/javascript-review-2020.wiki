1. [Recursion and stack]()
1. [Rest parameters and spread operator]()
1. [Closure]()
1. [The old "var"]()
1. [Global object]()
1. [Function object, NFE]()
1. [The "new Function" syntax]()
1. [Scheduling: setTimeout and setInterval]()
1. [Decorators and forwarding, call/apply]()
1. [Function binding]()
1. [Currying and partials]()
1. [Arrow functions revisited]()

# RECURSION AND STACK


# REST PARAMETERS AND SPREAD OPERATOR

When we see `"..."` in the code, it is either [rest parameters or the spread operator](https://javascript.info/rest-parameters-spread-operator).

There's an easy way to distinguish between them:

### Rest parameters `...`
* When `...` is at the end of function parameters, it's "[rest parameters](https://javascript.info/rest-parameters-spread-operator#rest-parameters)" and gathers the rest of the list into the array.


```js
function showName(firstName, lastName, ...titles) {
  alert( firstName + ' ' + lastName ); // Julius Caesar

  // the rest go into titles array
  // i.e. titles = ["Consul", "Imperator"]
  alert( titles[0] ); // Consul
  alert( titles[1] ); // Imperator
  alert( titles.length ); // 2
}

showName("Julius", "Caesar", "Consul", "Imperator");
```
* _The rest parameters must be at the end_

* Rest parameters are used to create functions that accept any number of arguments.

### Spread operator
* When `...` occurs in a function call or alike, it's called a "[spread operator](https://javascript.info/rest-parameters-spread-operator#spread-operator)" and expands an array into the list.

```js
let arr1 = [1, -2, 3, 4];
let arr2 = [8, 3, -8, 1];

alert( Math.max(...arr1, ...arr2) ); // 8
```

* The spread operator is used to pass an array to functions that normally require a list of many arguments.

**Together they help to travel between a list and an array of parameters with ease.**

### The “arguments” variable
All [arguments](https://javascript.info/rest-parameters-spread-operator#the-arguments-variable) of a function call are also available in "old-style" `arguments`: array-like iterable object.

```js 
function showName() {
  alert( arguments.length );
  alert( arguments[0] );
  alert( arguments[1] );

  // it's iterable
  // for(let arg of arguments) alert(arg);
}

// shows: 2, Julius, Caesar
showName("Julius", "Caesar");

// shows: 1, Ilya, undefined (no second argument)
showName("Ilya");
```

# CLOSURE
# THE OLD "VAR"
# GLOBAL OBJECT
# FUNCTION OBJECT, NFE
# THE "NEW FUNCTION" SYNTAX
# SCHEDULING: SETTIMEOUT AND SETINTERVAL
# DECORATORS AND FORWARDING, CALL/APPLY
# FUNCTION BINDING
# CURRYING AND PARTIALS
# ARROW FUNCTIONS REVISITED
