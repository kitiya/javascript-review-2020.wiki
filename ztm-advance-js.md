# JavaScript Foundation I
### JavaScript Engine
Parser => AST => Interpreter -> Profiler -> Complier => Optimized Code
Parser => AST => Interpreter => Bytecode

### Interpreters and Compliers
JIT compiler


### Babel + TypeScript
Have you heard of `Babel` or `TypeScript`? They are heavily used in the Javascript ecosystem and you should now have a good idea of what they are:

Babel is a Javascript compiler that takes your modern JS code and returns browser compatible JS (older JS code).
Typescript is a superset of Javascript that compiles down to Javascript.

Both of these do exactly what compilers do: Take one language and convert it into a different one!

### Inside the V8 Engine


### Writing Optimized Code
- avoid: inline caching, hidden classes
- avoid: eval(), arguments, for in, with, delete


### WebAssembly

### CALL STACK & MEMORY HEAP

### Stackoverflow & Memory Leaks

### Garbage Collection

### Memory Leak
- Global variable
- Event listeners
- setInterval() function

### Single Threaded


### Javascript Runtime
* Call Stack
* Web APIs => Asynchronous (eg. DOM, fetch(), setTimeout())
* Callback queue

### Node.js Runtime


# JavaScript Foundation II
### Creation Context

### Execution Context
- Global Object
- this


### Lexical Environment
In javascript, our **lexical scope** (available data + variables where the function was defined) determines our available variables. Not where the function is called (dynamic scope).

### Hoisting
**Hoisting** is a JavaScript mechanism where variables and function declarations are moved to the top of their scope before code execution. Remember that JavaScript only hoists declarations, not initialization.
* `function` are fully hoisted.
* `var`: partially hoisted.
* `let`, `const` doesn't support hoisted.

### Function Invocation
```
// function declaration
function sing() {
  console.log("la..la..la..");
}

// function expression: doesn't support hoisted
var sing1 = function() {
  console.log("la..");
}

// function expression: doesn't support hoisted
var sing2 = () => {
  console.log("la..la");
}
```

#### Arguments Keyword

#### Variable Environment (inside the execution context)
* Each execution context has its own variable environment

### Scope Chain
* Global lexical environment
* Function lexical environment

#### JS is weird
* leakage global variables
* enclosing function

### Function Scope vs Block Scope
* JS uses function scope when using `var`
* with `let` and `const`, JS uses a block scope


### Global Variables
* One of the issues of the global variables is polluting the global namespace

#### IIFE (Immediately Invoked Function Expression)
```js
// an example of IIFE
(function() {
  // do something
})();
```


### `this` Keyword
**`this`** is the **object** that the function is a property of.


### Dynamic Scope vs Lexical Scope 
// TODO: add example code from the tutorial.
* The `this` keyword is not a lexical scope. It doesn't matter where it is written, it matters how the function was called.
* Everything in JavaScript is actually a lexical scope (how you write it determines what we have available), except for the `this` keyword.
* The `this` keyword is actually a dynamic scope. It doesn't matter where it's run, it matters how the function was called.

**To avoid the pitfall.**
1. using the arrow function
2. using the `bind` function
3. using `var self = this;`

[Javascript ES6 — Arrow Functions and Lexical `this`](https://medium.com/hackernoon/javascript-es6-arrow-functions-and-lexical-this-f2a3e2a5e8c4)

### Context vs Scope
