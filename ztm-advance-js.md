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
