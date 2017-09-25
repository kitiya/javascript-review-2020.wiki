1. [Recursion and stack](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#recursion-and-stack)
1. [Rest parameters and spread operator](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#rest-parameters-and-spread-operator)
1. [Closure](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#closure)
1. [The old "var"](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#the-old-var)
1. [Global object](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#global-object)
1. [Function object, NFE](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#function-object-nfe)
1. [The "new Function" syntax](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#the-new-function-syntax)
1. [Scheduling: setTimeout and setInterval](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#scheduling-settimeout-and-setinterval)
1. [Decorators and forwarding, call/apply](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#decorators-and-forwarding-callapply)
1. [Function binding](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#function-binding)
1. [Currying and partials](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#currying-and-partials)
1. [Arrow functions revisited](https://github.com/kitiya/javascript-review/wiki/06-Advanced-Working-with-Functions#arrow-functions-revisited)

# RECURSION AND STACK
[_[More details from JS Info...]_](https://javascript.info/recursion)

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
[_[More details from JS Info...]_](https://javascript.info/closure)
## Lexical Environment
To understand what's going on, let's first discuss what a "variable" technically is.

In JavaScript, every running function, code block and the script as a whole have an associated object named *Lexical Environment*.

The Lexical Environment object consists of two parts:

1. *Environment Record* -- an object that has all local variables as its properties (and some other information like the value of `this`).
2. A reference to the *outer lexical environment*, usually the one associated with the code lexically right outside of it (outside of the current figure brackets).

So, a "variable" is just a property of the special internal object, Environment Record. "To get or change a variable" means "to get or change the property of that object".

### Function Declaration

Function Declarations are special. Unlike `let` variables, they are processed not when the execution reaches them, but when a Lexical Environment is created. For the global Lexical Environment, it means the moment when the script is started.

...And that is why we can call a function declaration before it is defined.

### Inner and outer Lexical Environment

![lexical environment](https://javascript.info/article/closure/lexical-environment-simple.png)

During the function call we have two Lexical Environments: the inner one (for the function call) and the outer one (global):

- The inner Lexical Environment corresponds to the current execution of  `say`. It has a single variable: `name`, the function argument. We called `say("John")`, so the value of `name` is `"John"`.
- The outer Lexical Environment is the global Lexical Environment.

The inner Lexical Environment has the `outer` reference to the outer one.

**When a code wants to access a variable -- it is first searched in the inner Lexical Environment, then in the outer one, then the more outer one and so on until the end of the chain.**

If a variable is not found anywhere, that's an error in strict mode. Without `use strict`, an assignment to an undefined variable creates a new global variable, for backwards compatibility.

**A function gets outer variables as they are now, the most recent values.**

```js
let name = "John";

function sayHi() {
  alert("Hi, " + name);
}

name = "Pete"; // (*)

sayHi(); // Pete
```

**Lexical Environment is a specification object**

"Lexical Environment" is a specification object. We can't get this object in our code and manipulate it directly.

## Nested functions

```js
function makeCounter() {
  let count = 0;

  return function() {
    return count++; // has access to the outer counter
  };
}

let counter = makeCounter();

alert( counter() ); // 0
alert( counter() ); // 1
alert( counter() ); // 2
```
## Environments in detail 
[_[More Details - great explaination from JS Info ...]_](https://javascript.info/closure#environments-in-detail)

### Closures
There is a general programming term "closure", that developers generally should know.

A [closure](https://en.wikipedia.org/wiki/Closure_(computer_programming)) is a function that remembers its outer variables and can access them. In some languages, that's not possible, or a function should be written in a special way to make it happen. But as explained above, in JavaScript all functions are naturally closures (there is only one exclusion, to be covered in <info:new-function>).

That is: they automatically remember where they are created using a hidden `[[Environment]]` property, and all of them can access outer variables.

When on an interview a frontend developer gets a question about "what's a closure?", a valid answer would be a definition of the closure and an explanation that all functions in JavaScript are closures, and maybe few more words about technical details: the `[[Environment]]` property and how Lexical Environments work.

## Code blocks and loops, IIFE

The examples above concentrated on functions. But Lexical Environments also exist for code blocks `{...}`.

They are created when a code block runs and contain block-local variables.

### Code blocks

We also can use a "bare" code block `{…}` to isolate variables into a "local scope".

```js
{
  // do some job with local variables that should not be seen outside

  let message = "Hello";

  alert(message); // Hello
}

alert(message); // Error: message is not defined
```
### IIFE

In old scripts, one can find so-called "immediately-invoked function expressions" (abbreviated as IIFE) used for this purpose.

```js run
(function() {

  let message = "Hello";

  alert(message); // Hello

})();
```
There are other ways to tell JavaScript that we mean Function Expression:

```js
// Ways to create IIFE

(function() {
  alert("Brackets around the function");
})();

(function() {
  alert("Brackets around the whole thing");
}());

!function() {
  alert("Bitwise NOT operator starts the expression");
}();

+function() {
  alert("Unary plus starts the expression");
}();
```

## Garbage collection

Lexical Environment objects that we've been talking about are subjects to same memory management rules as regular values.

### Real-life optimizations

As we've seen, in theory while a function is alive, all outer variables are also retained.

But in practice, JavaScript engines try to optimize that. They analyze variable usage and if it's easy to see that an outer variable is not used -- it is removed.

**An important side effect in V8 (Chrome, Opera) is that such variable will become unavailable in debugging.**

Try running the example below with the open Developer Tools in Chrome.

When it pauses, in console type `alert(value)`.

```js
function f() {
  let value = Math.random();

  function g() {
    debugger; // in console: type alert( value ); No such variable!
  }

  return g;
}

let g = f();
g();
```

As you could see -- there is no such variable! In theory, it should be accessible, but the engine optimized it out.

That may lead to funny (if not such time-consuming) debugging issues. One of them -- we can see a same-named outer variable instead of the expected one:

```js run global
let value = "Surprise!";

function f() {
  let value = "the closest value";

  function g() {
    debugger; // in console: type alert( value ); Surprise!
  }

  return g;
}

let g = f();
g();
```

# THE OLD "VAR"
[_[More details from JS Info...]_](https://javascript.info/var)

In the very first chapter about variables, we mentioned three ways of variable declaration:

1. `let`
2. `const`
3. `var`

`let` and `const` behave exactly the same way in terms of Lexical Environments.

But `var` is a very different beast, that originates from very old times. It's generally not used in modern scripts, but still lurks in the old ones.

## "var" has no block scope

`var` variables are either function-wide or global, they are visible through blocks.


```js
if (true) {
  var test = true; // use "var" instead of "let"
}

alert(test); // true, the variable lives after if
```


If a code block in inside a function, then `var` becomes a function-level variable:

```js
function sayHi() {
  if (true) {
    var phrase = "Hello";
  }

  alert(phrase); // works
}

sayHi();
alert(phrase); // Error: phrase is not defined
```

## "var" are processed at the function start

In other words, `var` variables are defined from the beginning of the function, no matter where the definition is (assuming that the definition is not in the nested function).

```js
function sayHi() {
  phrase = "Hello"; // (*)

  if (false) {
    var phrase;
  }

  alert(phrase); // Hello
}
```

People also call such behavior "hoisting" (raising), because all `var` are "hoisted" (raised) to the top of the function.

So in the example above, `if (false)` branch never executes, but that doesn't matter. The `var` inside it is processed in the beginning of the function, so at the moment of `(*)` the variable exists.

### Declarations are hoisted, but assignments are not.

That's better to demonstrate with an example, like this:

```js
function sayHi() {
  alert(phrase);  

  var phrase = "Hello";
}

sayHi(); // undefined
```

The declaration is processed at the start of function execution ("hoisted"), but the assignment always works at the place where it appears. So the code works essentially like this:

```js run
function sayHi() {
  var phrase; // declaration works at the start...

  alert(phrase); // undefined

  phrase = "Hello"; // ...assignment - when the execution reaches it.
}

sayHi(); // undefined
```

Because all `var` declarations are processed at the function start, we can reference them at any place. But variables are undefined until the assignments.

# GLOBAL OBJECT
[_[More details from JS Info...]_](https://javascript.info/global-object)

In a browser the global object is named "window", for Node.JS it is "global", for other environments it may have another name.

It does two things:

1. Provides access to built-in functions and values, defined by the specification and the environment.
    For instance, we can call `alert` directly or as a method of `window`:

    ```js
    alert("Hello");

    // the same as
    window.alert("Hello");
    ```

    The same applies to other built-ins. E.g. we can use `window.Array` instead of `Array`.

2. Provides access to global Function Declarations and `var` variables. We can read and write them using its properties, for instance:

    ```js
    var phrase = "Hello";

    function sayHi() {
      alert(phrase);
    }

    // can read from window
    alert( window.phrase ); // Hello (global var)
    alert( window.sayHi ); // function (global function declaration)

    // can write to window (creates a new global variable)
    window.test = 5;

    alert(test); // 5
    ```

...But the global object does not have variables declared with `let/const`!

```js 
let user = "John";
alert(user); // John

alert(window.user); // undefined, don't have let
alert("user" in window); // false
```

### The global object is not a global Environment Record
In versions of ECMAScript prior to ES-2015, there were no `let/const` variables, only `var`. And global object was used as a global Environment Record (wordings were a bit different, but that's the gist).

But starting from ES-2015, these entities are split apart. There's a global Lexical Environment with its Environment Record. And there's a global object that provides *some* of the global variables.

As a practical difference, global `let/const` variables are definitively properties of the global Environment Record, but they do not exist in the global object.

Naturally, that's because the idea of a global object as a way to access "all global things" comes from ancient times. Nowadays is not considered to be a good thing. Modern language features like `let/const` do not make friends with it, but old ones are still compatible.

# FUNCTION OBJECT, NFE
[_[More details from JS Info...]_](https://javascript.info/function-object)

Functions are objects.

Function objects contain few sometimes-useable properties.

## The “name” property
name – the function name. Exists not only when given in the function definition, but also for assignments and object properties.

```js
let user = {
  sayHi() { // ... },

  sayBye: function() { // ... }
}

alert(user.sayHi.name); // sayHi
alert(user.sayBye.name); // sayBye
```

## The “length” property
length – the number of arguments in the function definition. Rest parameters are not counted.

```js
function f1(a) {}
function f2(a, b) {}
function many(a, b, ...more) {}

alert(f1.length); // 1
alert(f2.length); // 2
alert(many.length); // 2
```

## Custom properties

Also, functions may carry additional properties. Many well-known JavaScript libraries make a great use of this feature.

```js run
function sayHi() {
  alert("Hi");

  // let's count how many times we run
  sayHi.counter++;
}
sayHi.counter = 0; // initial value

sayHi(); // Hi
sayHi(); // Hi

alert( `Called ${sayHi.counter} times` ); // Called 2 times
```

#### A property is not a variable
A property assigned to a function like `sayHi.counter = 0` does *not* define a local variable `counter` inside it. In other words, a property `counter` and a variable `let counter` are two unrelated things.

We can treat a function as an object, store properties in it, but that has no effect on its execution. Variables never use function properties and vice versa. These are just parallel words.

## Named Function Expression

If the function is declared as a Function Expression (not in the main code flow), and it carries the name, then it is called Named Function Expression. The name can be used inside to reference itself, for recursive calls or such.

[_[See good full explanation from JS Info.]_](https://javascript.info/function-object#named-function-expression)

```js
let sayHi = function *!*func*/!*(who) {
  alert(`Hello, ${who}`);
};
```

There are two special things about the name `func`:

1. It allows to reference the function from inside itself.
2. It is not visible outside of the function.

```js
let sayHi = function *!*func*/!*(who) {
  if (who) {
    alert(`Hello, ${who}`);
  } else {

    func("Guest"); // use func to re-call itself
  }
};

sayHi(); // Hello, Guest

// But this won't work:
func(); // Error, func is not defined (not visible outside of the function)
```

# THE "NEW FUNCTION" SYNTAX
[_[More details from JS Info...]_](https://javascript.info/new-function)

## The syntax
All arguments of `new Function` are strings. Parameters go first, and the body is the last.

```js
let sum = new Function('arg1', 'arg2', 'return arg1 + arg2');

alert( sum(1, 2) ); // 3
```

For historical reasons, arguments can also be given as a comma-separated list. 

These three mean the same:

```js 
new Function('a', 'b', ' return a + b; '); // basic syntax
new Function('a, b', ' return a + b; '); // comma-separated
new Function('a , b', ' return a + b; '); // comma-separated with spaces
```

The major difference from other ways we've seen -- the function is created literally from a string, that is passed at run time. 

All previous declarations required us, programmers, to write the function code in the script.

But `new Function` allows to turn any string into a function, for example we can receive a new function from the server and then execute it:

```js
let str = ... receive the code from the server dynamically ...

let func = new Function(str);
func();
```

It is used in very specific cases, like when we receive the code from the server, or to dynamically compile a function from a template. The need for that usually arises at advanced stages of development.

## The closure

Usually, a function remembers where it was born in the special property `[[Environment]]`. It references the Lexical Environment from where it's created.

But when a function is created using `new Function`, its `[[Environment]]` references not the current Lexical Environment, but instead the global one.


```js

function getFunc() {
  let value = "test";

*!*
  let func = new Function('alert(value)');
*/!*

  return func;
}

getFunc()(); // error: value is not defined
```

Compare it with the regular behavior:

```js
function getFunc() {
  let value = "test";

*!*
  let func = function() { alert(value); };
*/!*

  return func;
}

getFunc()(); // *!*"test"*/!*, from the Lexical Environment of getFunc
```

This special feature of `new Function` looks strange, but appears very useful in practice.

If we need to pass something to a function, created by new Function, we should pass it explicitly as arguments.

The “sum” function actually does that right:

```js
*!*
let sum = new Function('a', 'b', ' return a + b; ');
*/!*

let a = 1, b = 2;

*!*
// outer values are passed as arguments
alert( sum(a, b) ); // 3
*/!*
```

# SCHEDULING: SETTIMEOUT AND SETINTERVAL
[_[More details from JS Info...]_](https://javascript.info/settimeout-setinterval)

## Scheduling: setTimeout and setInterval

We may decide to execute a function not right now, but at a certain time later. That's called "scheduling a call".

There are two methods for it:

- `setTimeout` allows to run a function once after the interval of time.
- `setInterval` allows to run a function regularly with the interval between the runs.

These methods are not a part of JavaScript specification. But most environments have the internal scheduler and provide these methods. In particular, they are supported in all browsers and Node.JS.

## setTimeout
**The syntax:**

```js
let timerId = setTimeout(func|code, delay[, arg1, arg2...])
```

**Parameters:**

`func|code`
: Function or a string of code to execute.
Usually, that's a function. For historical reasons, a string of code can be passed, but that's not recommended.

`delay`
: The delay before run, in milliseconds (1000 ms = 1 second).

`arg1`, `arg2`...
: Arguments for the function (not supported in IE9-)


```js
function sayHi(phrase, who) {
  alert( phrase + ', ' + who );
}

setTimeout(sayHi, 1000, "Hello", "John"); // Hello, John
```

### Canceling with clearTimeout

A call to `setTimeout` returns a "timer identifier" `timerId` that we can use to cancel the execution.

```js
let timerId = setTimeout(() => alert("never happens"), 1000);
alert(timerId); // timer identifier

clearTimeout(timerId);
alert(timerId); // same identifier (doesn't become null after canceling)
```

## setInterval

Method `setInterval` has the same syntax as `setTimeout`:

```js
let timerId = setInterval(func|code, delay[, arg1, arg2...])
```

All arguments have the same meaning. But unlike `setTimeout` it runs the function not only once, but regularly after the given interval of time.

To stop further calls, we should call `clearInterval(timerId)`.

The following example will show the message every 2 seconds. After 5 seconds, the output is stopped:

```js
// repeat with the interval of 2 seconds
let timerId = setInterval(() => alert('tick'), 2000);

// after 5 seconds stop
setTimeout(() => { clearInterval(timerId); alert('stop'); }, 5000);
```

#### Modal windows freeze time in Chrome/Opera/Safari
In browsers IE and Firefox the internal timer continues "ticking" while showing `alert/confirm/prompt`, but in Chrome, Opera and Safari the internal timer becomes "frozen".

So if you run the code above and don't dismiss the `alert` window for some time, then in Firefox/IE next `alert` will be shown immediately as you do it (2 seconds passed from the previous invocation), and in Chrome/Opera/Safari -- after 2 more seconds (timer did not tick during the `alert`).

## Recursive setTimeout

There are two ways of running something regularly.

One is `setInterval`. The other one is a recursive `setTimeout`, like this:

```js
/** instead of:
let timerId = setInterval(() => alert('tick'), 2000);
*/

let timerId = setTimeout(function tick() {
  alert('tick');
*!*
  timerId = setTimeout(tick, 2000); // (*)
*/!*
}, 2000);
```

The `setTimeout` above schedules next call right at the end of the current one `(*)`.

Recursive `setTimeout` is more flexible method than `setInterval`. This way the next call may be scheduled differently, depending on the results of the current one.

**Recursive `setTimeout` guarantees a delay between the executions, `setInterval` -- does not.**

Let's compare two code fragments. The first one uses `setInterval`:

```js
let i = 1;
setInterval(function() {
  func(i);
}, 100);
```

The second one uses recursive `setTimeout`:

```js
let i = 1;
setTimeout(function run() {
  func(i);
  setTimeout(run, 100);
}, 100);
```

For `setInterval` the internal scheduler will run `func(i)` every 100ms:

![setInterval](https://javascript.info/article/settimeout-setinterval/setinterval-interval.png)

**The real delay between `func` calls for `setInterval` is less than in the code!**

And here is the picture for recursive `setTimeout`:

![setTimeout](https://javascript.info/article/settimeout-setinterval/settimeout-interval.png)

**Recursive `setTimeout` guarantees the fixed delay (here 100ms).**

That's because a new call is planned at the end of the previous one.

### Garbage collection
When a function is passed in `setInterval/setTimeout`, an internal reference is created to it and saved in the scheduler. It prevents the function from being garbage collected, even if there are no other references to it.

```js
// the function stays in memory until the scheduler calls it
setTimeout(function() {...}, 100);
```

For `setInterval` the function stays in memory until `cancelInterval` is called.

There's a side-effect. A function references the outer lexical environment, so, while it lives, outer variables live too. They may take much more memory than the function itself. So when we don't need the scheduled function any more, it's better to cancel it, even if it's very small.

## setTimeout(...,0)

There's a special use case: `setTimeout(func, 0)`.

This schedules the execution of `func` as soon as possible. But scheduler will invoke it only after the current code is complete.

So the function is scheduled to run "right after" the current code. In other words, *asynchronously*.

For instance, this outputs "Hello", then immediately "World":

```js
setTimeout(() => alert("World"), 0);

alert("Hello1");
alert("Hello2");
```

The first line "puts the call into calendar after 0ms". But the scheduler will only "check the calendar" after the current code is complete, so `"Hello1"` and `"Hello2"` is first, and `"World"` -- after it.

**Some use cases of `setTimeout(...,0)`:**
- To split CPU-hungry tasks into pieces, so that the script doesn't "hang"
- To let the browser do something else while the process is going on (paint the progress bar).

### Splitting CPU-hungry tasks
[_[See more details from JS Info]_](https://javascript.info/settimeout-setinterval#splitting-cpu-hungry-tasks)

### Allowing the browser to render
[_[See more details from JS Info]_](https://javascript.info/settimeout-setinterval#allowing-the-browser-to-render)










# DECORATORS AND FORWARDING, CALL/APPLY
[_[More details from JS Info...]_](https://javascript.info/call-apply-decorators)

# FUNCTION BINDING
[_[More details from JS Info...]_](https://javascript.info/bind)

# CURRYING AND PARTIALS
[_[More details from JS Info...]_](https://javascript.info/currying-partials)

# ARROW FUNCTIONS REVISITED
[_[More details from JS Info...]_](https://javascript.info/arrow-functions)

