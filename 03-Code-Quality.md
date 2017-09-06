Contents
1. [Debugging in Chrome](https://javascript.info/debugging-chrome)
1. [Coding style](https://javascript.info/coding-style)
1. [Comments](https://github.com/kitiya/javascript-review/wiki/03-Code-Quality#comments)
1. [Ninja code](https://github.com/kitiya/javascript-review/wiki/03-Code-Quality#ninja-code)
1. [Automated testing with mocha](https://github.com/kitiya/javascript-review/wiki/03-Code-Quality/#automated-testing-with-mocha)
1. [Polyfills](https://github.com/kitiya/javascript-review/wiki/03-Code-Quality#polyfills)

# DEBUGGING IN CHROME
[Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/)
# CODE STYLE

## Syntax
A cheatsheet with the rules

![styling rules](https://javascript.info/article/coding-style/code-style.png)

## Style guides

A [style guide](https://javascript.info/coding-style#style-guides) contains general rules about “how to write”: which quotes to use, how many spaces to indent, where to put line breaks, etc. A lot of minor things.

* [Google JavaScript Style Guide](https://google.github.io/styleguide/javascriptguide.xml)


## Automate linters
There are tools that can check the code style automatically. They are called “[linters](https://javascript.info/coding-style#automated-linters)”.


# COMMENTS
[Comments](https://javascript.info/comments) can be single-line: starting with `//` and multiline: `/* ... */`.

## Summary

An important sign of a good developer is comments: their presence and even their absense.

Good comments allow us to maintain the code well, come back to it after a delay and use it more effectively.

Comment this:
* Overall architecture, high-level view.
* Function usage.
* Important solutions, especially when not immediately obvious.

Evade comments:
* That tell “how code works” and “what it does”.
* Put them only if it’s impossible to make the code so simple and self-descriptive that it doesn’t require those.

Comments are also used for auto-documenting tools like [JSDoc3](https://github.com/jsdoc3/jsdoc): they read them and generate HTML-docs (or docs in another format).

# NINJA CODE

Programmer [ninjas](https://javascript.info/ninja-code) of the past used these tricks to make code maintainers cry. Code review gurus look for them in test tasks. Novice developers sometimes use them even better than programmer ninjas.

# AUTOMATED TESTING WITH [MOCHA](https://javascript.info/testing-mocha)
## Why we need tests?

When testing a code by manual re-runs, it’s easy to miss something.

That’s very typical. When we develop something, we keep a lot of possible use cases in mind. But it’s hard to expect a programmer to check all of them manually after every change. So it becomes easy to fix one thing and break another one.

**Automated testing means that tests are written separately, in addition to the code. They can be executed easily and check all the main use cases.**

## Behavior Driven Development (BDD)

Let’s use a technique named Behavior Driven Development or, in short, BDD. That approach is used among many projects. BDD is not just about testing. That’s more.

**BDD is three things in one: tests AND documentation AND examples.**

## Development of “pow”: the spec
Before creating the code of pow, we can imagine what the function should do and describe it.

Such description is called a specification or, in short, a spec, and looks like this:

    describe("pow", function() {

      it("raises to n-th power", function() {
        assert.equal(pow(2, 3), 8);
      });

    });

A spec has three main building blocks that you can see above:

    describe("title", function() { ... })

What functionality we’re describing. Uses to group “workers” – the `it` blocks. In our case we’re describing the function `pow`.

    it("title", function() { ... })

In the title of `it` we in a human-readable way describe the particular use case, and the second argument is a function that tests it.

    assert.equal(value1, value2)

The code inside `it` block, if the implementation is correct, should execute without errors.

## The spec in action

Here in the tutorial we’ll be using the following JavaScript libraries for tests:

[Mocha](http://mochajs.org/) – the core framework: it provides common testing functions including describe and it and the main function that runs tests.
[Chai](http://chaijs.com/) – the library with many assertions. It allows to use a lot of different assertions, for now we need only assert.equal.
[Sinon](http://sinonjs.org/) – a library to spy over functions, emulate built-in functions and more, we’ll need it much later.
These libraries are suitable for both in-browser and server-side testing. Here we’ll consider the browser variant.

The full HTML page with these frameworks and pow spec:

    <!DOCTYPE html>
    <html>
    <head>
      <!-- add mocha css, to show results -->
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/mocha/3.2.0/mocha.css">
      <!-- add mocha framework code -->
      <script src="https://cdnjs.cloudflare.com/ajax/libs/mocha/3.2.0/mocha.js"></script>
      <script>
        mocha.setup('bdd'); // minimal setup
      </script>
      <!-- add chai -->
      <script src="https://cdnjs.cloudflare.com/ajax/libs/chai/3.5.0/chai.js"></script>
      <script>
        // chai has a lot of stuff, let's make assert global
        let assert = chai.assert;
      </script>
    </head>

    <body>

      <script>
        function pow(x, n) {
          if (n < 0) return NaN;
      
          if (Math.round(n) != n) return NaN;

          let result = 1;

          for (let i = 0; i < n; i++) {
            result *= x;
          }

          return result;
        }
      </script>

      <!-- the script with tests (describe, it...) -->
      <script src="test.js"></script>

      <!-- the element with id="mocha" will contain test results -->
      <div id="mocha"></div>

      <!-- run tests! -->
      <script>
        mocha.run();
      </script>
    </body>

    </html>

An external script "test.js"

    // verstion 6: Extending the spec
    describe("pow", function() {

      it("for negative n the result is NaN", function() {
        assert.isNaN(pow(2, -1));
      });

      it("for non-integer n the result is NaN", function() {
        assert.isNaN(pow(2, 1.5));
      });

      describe("raises x to power 3", function() {

        function makeTest(x) {
          let expected = x * x * x;
          it(`${x} in the power 3 is ${expected}`, function() {
            assert.equal(pow(x, 3), expected);
          });
        }

        for (let x = 1; x <= 5; x++) {
          makeTest(x);
        }
      });

# [POLYFILLS](https://javascript.info/polyfills)
The JavaScript language steadily evolves. New proposals to the language appear regularly, they are analyzed and, if considered worthy, are appended to the list at [github-ecma262](https://tc39.github.io/ecma262/) and then progress to the [specification](http://www.ecma-international.org/publications/standards/Ecma-262.htm).

It’s quite common for an engine to implement only the part of the standard.

A good page to see the current state of support for language features is [ECMA Script - compatibility table](https://kangax.github.io/compat-table/es6/) (it’s big, we have a lot to study yet).

Babel
[Babel](https://babeljs.io/) is a transpiler. It rewrites modern JavaScript code into the previous standard.

Actually, there are two parts in Babel:

1. First, the transpiler program, which rewrites the code.
1. Second, the polyfill.


