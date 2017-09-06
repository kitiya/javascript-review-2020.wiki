Contents
1. [Objects](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#objects)
1. [Garbage collection](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#garbage-collection)
1. [Symbol type](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#symbol-type)
1. [Object methods, "this"](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#object-methods-this) // NEED MORE REVEIW ???
1. [Object to primitive conversion](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#object-to-primitive-conversion)
1. [Constructor, operator "new"](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#constructor-operator-new) // TODO: Task - new calculator

# OBJECTS

## Summary

Objects are associative arrays with several special features.

They store properties (key-value pairs), where:

* Property keys must be strings or symbols (usually strings).
* Values can be of any type.

To access a property, we can use:

* The dot notation: obj.property.
* Square brackets notation obj["property"]. Square brackets allow to take the key from a variable, like obj[varWithKey].
 
Additional operators:

* To delete a property: `delete obj.prop`.
* To check if a property with the given key exists: `"key" in obj`.
* To iterate over an object: `for(let key in obj)` loop.

Objects are assigned and copied by reference. In other words, a variable stores not the “object value”, but a “reference” (address in memory) for the value. So copying such a variable or passing it as a function argument copies that reference, not the object. All operations via copied references (like adding/removed properties) are performed on the same single object.

To make a “real copy” (a clone) we can use `Object.assign` or [_.cloneDeep(obj)](https://lodash.com/docs/4.17.4#cloneDeep).

## Literals and properties
A property has a key (also known as “name” or “identifier”) before the colon `":"` and a value to the right of it.

    let user = {     // an object
      name: "John",  // by key "name" store value "John"
      age: 30        // by key "age" store value 30
    };

We can add, remove and read files from it any time.

    user.isAdmin = true;

To remove a property, we can use delete operator:

    delete user.age;

We can also use multiword property names, but then they must be quoted:

    let user = {
      name: "John",
      age: 30,
      "likes birds": true  // multiword property name must be quoted
    };

**Trailing comma**
The last property in the list may end with a comma:

    let user = {
      name: "John",
      age: 30,
    }

## Square brackets
For multiword properties, the dot access doesn’t work:

    let user = {};

    // set
    user["likes birds"] = true;

    // get
    alert(user["likes birds"]); // true

    // delete
    delete user["likes birds"];

Square brackets also provide a way to obtain the property name as the result of any expression – as opposed to a literal string – like from a variable as follows:

    let key = "likes birds";

    // same as user["likes birds"] = true;
    user[key] = true;

### Computed properties

We can use square brackets in an object literal. That’s called _computed properties_.

     let fruit = prompt("Which fruit to buy?", "apple");

     let bag = {
       [fruit]: 5, // the name of the property is taken from the variable fruit
     };

     alert( bag.apple ); // 5 if fruit="apple"

The meaning of a computed property is simple: `[fruit]` means that the property name should be taken from `fruit`.

So, if a visitor enters `"apple"`, `bag` will become `{apple: 5}`.

### Reserved words are allowed as property names
A variable cannot have a name equal to one of language-reserved words like “for”, “let”, “return” etc.

But for an object property, there’s no such restriction. Any name is fine:

    let obj = {
      for: 1,
      let: 2,
      return: 3
    }

    alert( obj.for + obj.let + obj.return );  // 6

Basically, any name is allowed, but there’s a special one: `"__proto__"` that gets special treatment for historical reasons. For instance, we can’t set it to a non-object value:

## Property value shorthand
In real code we often use existing variables as values for property names.

    function makeUser(name, age) {
      return {
        name: name,
        age: age
        // ...other properties
      };
    }

    let user = makeUser("John", 30);
    alert(user.name); // John

In the example above, properties have the same names as variables. The use-case of making a property from a variable is so common, that there’s a special property value shorthand to make it shorter.

    function makeUser(name, age) {
      return {
        name, // same as name: name
        age   // same as age: age
        // ...
      };
    }

## Existence check
A notable objects feature is that it’s possible to access any property. There will be no error if the property doesn’t exist! Accessing a non-existing property just returns `undefined`. It provides a very common way to test whether the property exists – to get it and compare vs undefined:

    let user = {};

    alert( user.noSuchProperty === undefined ); // true means "no such property"

There also exists a special operator `"in"` to check for the existence of a property.

    let user = { name: "John", age: 30 };

    alert( "age" in user ); // true, user.age exists
    alert( "blabla" in user ); // false, user.blabla doesn't exist

Please note that on the left side of `in` there must be a _property name_. That’s usually a quoted string.

If we omit quotes, that would mean a variable containing the actual name to be tested. 

    let user = { age: 30 };

    let key = "age";
    alert( key in user ); // true, takes the name from key and checks for such property

## The “for…in” loop
To walk over all keys of an object, there exists a special form of the loop: `for..in`. 

    let user = {
      name: "John",
      age: 30,
      isAdmin: true
    };

    for(let key in user) {
      // keys: values
      alert( key + ": " + user[key );  // name: John, age: 30, isAdmin: true
}

### [Ordered](https://javascript.info/object#ordered-like-an-object) like an object
Are objects ordered? In other words, if we loop over an object, do we get all properties in the same order that they are added in it? Can we rely on it?

The short answer is: “ordered in a special fashion”: **integer properties are sorted, others appear in creation order**.

## Copying by reference

One of the fundamental differences of objects vs primitives is that they are stored and copied “by reference”.

Primitive values: strings, numbers, booleans – are assigned/copied “as a whole value”.

**When an object variable is copied – the reference is copied, the object is not duplicated.**

    let user = { name: 'John' };

    let admin = user;

    admin.name = 'Pete'; // changed by the "admin" reference

    alert(user.name); // 'Pete', changes are seen from the "user" reference

The example above demonstrates that there is only one object. Like if we had a cabinet with two keys and used one of them (`admin`) to get into it. Then, if we later use the other key (`user`) we would see changes.

### Comparison by reference

The equality `==` and strict equality `===` operators for objects work exactly the same.

**Two objects are equal only if they are the same object.**

    let a = {};
    let b = a; // copy the reference

    alert( a == b ); // true, both variables reference the same object
    alert( a === b ); // true

### Const object
An object declared as const can be changed.

    const user = {
      name: "John"
    };

    user.age = 25; // (*)

    alert(user.age); // 25

It might seem that the line (*) would cause an error, but no, there’s totally no problem. That’s because const fixes the value of user itself. And here user stores the reference to the same object all the time. The line (*) goes inside the object, it doesn’t reassign user.

The const would give an error if we try to set user to something else, for instance:

    const user = {
      name: "John"
    };

    // Error (can't reassign user)
    user = {
      name: "Pete"
    };

## Cloning and merging, [Object.assign](https://javascript.info/object#cloning-and-merging-object-assign)
If we want to duplicate an object, then we need to create a new object and replicate the structure of the existing one by iterating over its properties and copying them on the primitive level.

    let user = {
      name: "John",
      age: 30
    };

    let clone = {}; // the new empty object

    // let's copy all user properties into it
    for (let key in user) {
      clone[key] = user[key];
    }

    // now clone is a fully independent clone
    clone.name = "Pete"; // changed the data in it

    alert( user.name ); // still John in the original object

Also we can use the method [Object.assign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) for that.

The syntax is:

    Object.assign(dest[, src1, src2, src3...])

* Arguments `dest`, and `src1, ..., srcN` (can be as many as needed) are objects.
* It copies the properties of all objects `src1, ..., srcN` into `dest`. In other words, properties of all arguments starting from the 2nd are copied into the 1st. Then it returns `dest`.

    let user = { name: "John" };

    let permissions1 = { canView: true };
    let permissions2 = { canEdit: true };

    // copies all properties from permissions1 and permissions2 into user
    Object.assign(user, permissions1, permissions2);

    // now user = { name: "John", canView: true, canEdit: true }

If the receiving object (user) already has the same named property, it will be overwritten:

    let user = { name: "John" };

    // overwrite name, add isAdmin
    Object.assign(user, { name: "Pete", isAdmin: true });

    // now user = { name: "Pete", isAdmin: true }

We also can use Object.assign to replace the loop for simple cloning:

    let user = {
      name: "John",
      age: 30
    };

    let clone = Object.assign({}, user);

## [Tasks](https://javascript.info/object#tasks): Objects

# [GARBAGE COLLECTION](https://javascript.info/garbage-collection)

## Summary

The main things to know:

* Garbage collection is performed automatically. We cannot force or prevent it.
* Objects are retained in memory while they are reachable.
* Being referenced is not the same as being reachable (from a root): a pack of interlinked objects can become unreachable as a whole.

Modern engines implement advanced algorithms of garbage collection.

# SYMBOL TYPE

## Summary

`Symbol` is a primitive type for unique identifiers.

Symbols are created with `Symbol(name)` call.

Symbols are always different values, even if they have the same name. If we want same-named symbols to be equal, then we should use the global registry: `Symbol.for(name)` returns (creates if needed) a global symbol with the given name. Multiple calls of `Symbol.for` return exactly the same symbol.

Symbols have two main use cases:

1. “Hidden” object properties. If we want to add a property into an object that “belongs” to another script or a library, we can create a symbol and use it as a property key. A symbolic property does not appear in `for..in`, so it won’t be occasionally listed. Also it won’t be accessed directly, because another script does not have our symbol, so it will not occasionally intervene into its actions. So we can “covertly” hide something into objects that we need, but others should not see, using symbolic properties.

1. There are many system symbols used by JavaScript which are accessible as `Symbol.*`. We can use them to alter some built-in behaviors. For instance, later in the tutorial we’ll use `Symbol.iterator` for iterables, `Symbol.toPrimitive` to setup object-to-primitive conversion and so on.

Technically, symbols are not 100% hidden. There is a built-in method `Object.getOwnPropertySymbols(obj)` that allows us to get all symbols. Also there is a method named `Reflect.ownKeys(obj)` that returns all keys of an object including symbolic ones. So they are not really hidden. But most libraries, built-in methods and syntax constructs adhere to a common agreement that they are. And the one who explicitly calls the aforementioned methods probably understands well what he’s doing.

## Symbols
By specification, object property keys may be either of string type, or of symbol type. Not numbers, not booleans, only strings or symbols, these two types.

“Symbol” value represents an unique identifier with a given name.

A value of this type can be created using `Symbol(name)`:

    // id is a symbol with the name "id"
    let id = Symbol("id");

**Symbols are guaranteed to be unique.** Even if we create many symbols with the same name, they are different values.

For instance, here are two symbols with the same name – they are not equal:

    let id1 = Symbol("id");
    let id2 = Symbol("id");

    alert(id1 == id2); // false

### Symbols don’t auto-convert to a string
Most values in JavaScript support implicit conversion to a string. For instance, we can alert almost any value, and it will work. Symbols are special. They don’t auto-convert.

    let id = Symbol("id");
    alert(id); // TypeError: Cannot convert a Symbol value to a string

## “Hidden” properties

Symbols allow us to create [“hidden” properties](https://javascript.info/symbol#hidden-properties) of an object, that no other part of code can occasionally access or overwrite.

### Symbols in a literal

If we want to use a symbol in an object literal, we need square brackets.

    let id = Symbol("id");

    let user = {
      name: "John",
      [id]: 123 // not just "id: 123"
    };

That’s because we need the value from the variable `id` as the key, not the string “id”.

### Symbols are skipped by for…in

Symbolic properties do not participate in `for..in` loop.

   let id = Symbol("id");
   let user = {
     name: "John",
     age: 30,
     [id]: 123
   };

   for(let key in user) alert(key); // name, age (no symbols)

   // the direct access by the symbol works
   alert( "Direct: " + user[id] );

That’s a part of the general “hiding” concept. If another script or a library loops over our object, it won’t unexpectedly access a symbolic property.

### In contrast, Object.assign copies both string and symbol properties:

    let id = Symbol("id");
    let user = {
      [id]: 123
    };

    let clone = Object.assign({}, user);

    alert( clone[id] ); // 123

There’s no paradox here. That’s by design. The idea is that when we clone an object or merge objects, we usually want all properties to be copied (including symbols like id).

### Property keys of other types are coerced to strings
We can only use strings or symbols as keys in objects. Other types are converted to strings.

    let obj = {
      0: "test" // same as "0": "test"
    };

    // both alerts access the same property (the number 0 is converted to string "0")
    alert( obj["0"] ); // test
    alert( obj[0] ); // test (same property)

## Global symbols

As we’ve seen, usually all symbols are different, even if they have the same name. But sometimes we want same-named symbols to be the same entities.

For instance, different parts of our application want to access symbol `"id"` meaning exactly the same property.

To achieve that, there exists a global symbol registry. We can create symbols in it and access them later, and it guarantees that repeated accesses by the same name return exactly the same symbol.

In order to create or read a symbol in the registry, use `Symbol.for(name)`.

    // read from the global registry
    let name = Symbol.for("name"); // if the symbol did not exist, it is created

    // read it again
    let nameAgain = Symbol.for("name");

    // the same symbol
    alert( name === nameAgain ); // true

Symbols inside the registry are called _global symbols_. If we want an application-wide symbol, accessible everywhere in the code .

### That sounds like Ruby
In some programming languages, like Ruby, there’s a single symbol per name.

In JavaScript, as we can see, that’s right for global symbols.

### Symbol.keyFor
For global symbols, not only `Symbol.for(name)` returns a symbol by name, but there’s a reverse call: `Symbol.keyFor(sym)`, that does the reverse: returns a name by a global symbol.

    let sym = Symbol.for("name");
    let sym2 = Symbol.for("id");

    // get name from symbol
    alert( Symbol.keyFor(sym) ); // name
    alert( Symbol.keyFor(sym2) ); // id

The `Symbol.keyFor` internally uses the global symbol registry to look up the name for the symbol. So it doesn’t work for non-global symbols. If the symbol is not global, it won’t be able to find it and return `undefined`.

    alert( Symbol.keyFor(Symbol.for("name")) ); // name, global symbol

    alert( Symbol.keyFor(Symbol("name2")) ); // undefined, non-global symbol

## System symbols
There exist many “system” symbols that JavaScript uses internally, and we can use them to fine-tune various aspects of our objects.

They are listed in the specification in the [Well-known symbols](https://tc39.github.io/ecma262/#sec-well-known-symbols) table:

* `Symbol.hasInstance`
* `Symbol.isConcatSpreadable`
* `Symbol.iterator`
* `Symbol.toPrimitive`
* …and so on.

# OBJECT METHODS, "THIS"

## Summary

* Functions that are stored in object properties are called “methods”.
* Methods allow objects to “act” like `object.doSomething()`.
* Methods can reference the object as `this`.

The value of `this` is defined at run-time.

* When a function is declared, it may use `this`, but that `this` has no value until the function is called.
* That function can be copied between objects.
* When a function is called in the “method” syntax: `object.method()`, the value of `this` during the call is `object`.

Please note that arrow functions are special: they have no `this`. When `this` is accessed inside an arrow function, it is taken from outside.

## Method examples
For the start, let’s teach the `user` to say hello:
    let user = {
      name: "John",
      age: 30
    };

    user.sayHi = function() {
      alert("Hello!");
    };

    user.sayHi(); // Hello!

Here we’ve just used a Function Expression to create the function and assign it to the property `user.sayHi` of the object.

Then we can call it. The user can now speak!

**A function that is the property of an object is called its method.**

we could use a pre-declared function as a method, like this:

    let user = {
      // ...
    };

    // first, declare
    function sayHi() {
      alert("Hello!");
    };

    // then add as a method
    user.sayHi = sayHi;

    user.sayHi(); // Hello!

### Method shorthand

There exists a shorter syntax for methods in an object literal:

    // these objects do the same

    let user = {
      sayHi: function() {
        alert("Hello");
      }
    };

    // method shorthand looks better, right?
    let user = {
      sayHi() { // same as "sayHi: function()"
        alert("Hello");
      }
    };

To tell the truth, the notations are not fully identical. There are subtle differences related to object inheritance (to be covered later), but for now they do not matter. In almost all cases the shorter syntax is preferred.

## “this” in methods
It’s common that an object method needs to access the information stored in the object to do its job.

For instance, the code inside user.sayHi() may need the name of the user.

**To access the object, a method can use the this keyword.**

The value of `this` is the object “before dot”, the one used to call the method.

    let user = {
      name: "John",
      age: 30,

      sayHi() {
        alert(this.name);
      }
    };

user.sayHi(); // John

Technically, it’s also possible to access the object without this, by referencing it via the outer variable:

    let `user` = {
      name: "John",
      age: 30,

      sayHi() {
        alert(`user`.name);
      }
    };


…But such code is unreliable. If we decide to copy `user` to another variable, e.g. `admin = user` and overwrite `user` with something else, then it will access the wrong object.

## “this” is not bound

In JavaScript, `“this”` keyword behaves unlike most other programming languages. First, it can be used in any function.

There’s no syntax error in the code like that:

    function sayHi() {
      alert( `this`.name );
    }

_The value of `this` is evaluated during the run-time. And it can be anything._

For instance, the same function may have different “this” when called from different objects:

    let user = { name: "John" };
    let admin = { name: "Admin" };

    function sayHi() {
      alert( this.name );
    }

    // use the same functions in two objects
    user.f = sayHi;
    admin.f = sayHi;

    // these calls have different this
    // "this" inside the function is the object "before the dot"
    user.f(); // John  (this == user)
    admin.f(); // Admin  (this == admin)

    admin['f'](); // Admin (dot or square brackets access the method – doesn't matter)

### The consequences of unbound `this`
If you come from another programming language, then you are probably used to the idea of a "bound this", where methods defined in an object always have `this` referencing that object.

In JavaScript `this` is “free”, its value is evaluated at call-time and does not depend on where the method was declared, but rather on what’s the object “before the dot”.

The concept of run-time evaluated `this` has both pluses and minuses. On the one hand, a function can be reused for different objects. On the other hand, greater flexibility opens a place for mistakes.

## [Internals: Reference Type](https://javascript.info/object-methods#internals-reference-type)

## Arrow functions have no “this”

Arrow functions are special: they don’t have their “own” this. If we reference this from such a function, it’s taken from the outer “normal” function.

For instance, here arrow() uses this from the outer user.sayHi() method:

    let user = {
      firstName: "Ilya",
      sayHi() {
        let arrow = () => alert(this.firstName);
        arrow();
      }
    };

    user.sayHi(); // Ilya

That’s a special feature of arrow functions, it’s useful when we actually do not want to have a separate this, but rather to take it from the outer context.

## [Tasks](https://javascript.info/object-methods#tasks): Objects Methods

# [OBJECT TO PRIMITIVE CONVERSION](https://javascript.info/object-toprimitive)
What happens when objects are added obj1 + obj2, subtracted obj1 - obj2 or printed using alert(obj)?

There are special methods in objects that do the conversion.

For objects, there’s no to-boolean conversion, because all objects are true in a boolean context. So there are only string and numeric conversions.

## Summary

The object-to-primitive conversion is called automatically by many built-in functions and operators that expect a primitive as a value.

There are 3 types (hints) of it:

* `"string"` (for `alert` and other string conversions)
* `"number"` (for maths)
* `"default"` (few operators)

The specification describes explicitly which operator uses which hint. There are very few operators that “don’t know what to expect” and use the `"default"` hint. Usually for built-in objects `"default"` hint is handled the same way as `"number"`, so in practice the last two are often merged together.

The conversion algorithm is:

1. Call `obj[Symbol.toPrimitive](hint)` if the method exists,
2. Otherwise if hint is `"string"`
   * try `obj.toString()` and `obj.valueOf()`, whatever exists.
3. Otherwise if hint is `"number"` or `"default"`
   * try `obj.valueOf()` and `obj.toString()`, whatever exists.

In practice, it’s often enough to implement only `obj.toString()` as a “catch-all” method for all conversions that return a “human-readable” representation of an object, for logging or debugging purposes.

# CONSTRUCTOR, OPERATOR "NEW"
The regular `{...}` syntax allows to create one object. But often we need to create many similar objects, like multiple users or menu items and so on.

That can be done using constructor functions and the `"new"` operator.

## Summary

* Constructor functions or, briefly, constructors, are regular functions, but there’s a common agreement to name them with capital letter first.
* Constructor functions should only be called using `new`. Such a call implies a creation of empty `this` at the start and returning the populated one at the end.

We can use constructor functions to make multiple similar objects.

JavaScript provides constructor functions for many built-in language objects: like `Date` for dates, `Set` for sets and others that we plan to study.

## Constructor function

Constructor functions technically are regular functions. There are two conventions though:

1. They are named with capital letter first.
1. They should be executed only with `"new"` operator.

    function User(name) {
      this.name = name;
      this.isAdmin = false;
    }

    let user = new User("Jack");

    alert(user.name); // Jack
    alert(user.isAdmin); // false

When a function is executed as `new User(...)`, it does the following steps:

1. A new empty object is created and assigned to `this`.
1. The function body executes. Usually it modifies `this`, adds new properties to it.
1. The value of `this` is returned.

In other words, `new User(...)` does something like:

    function User(name) {
      // this = {};  (implicitly)

      // add properties to this
      this.name = name;
      this.isAdmin = false;

      // return this;  (implicitly)
    }

So the result of `new User("Jack")` is the same object as:

    let user = {
      name: "Jack",
      isAdmin: false
    };

Now if we want to create other users, we can call `new User("Ann")`, `new User("Alice")` and so on. Much shorter than using literals every time, and also easy to read.

That’s the main purpose of constructors – to implement reusable object creation code.

Let’s note once again – technically, any function can be used as a constructor. That is: any function can be run with `new`, and it will execute the algorithm above. The “capital letter first” is a common agreement, to make it clear that a function is to be run with `new`.

### new function() { … }
If we have many lines of code all about creation of a single complex object, we can wrap them in constructor function, like this:

    let user = new function() {
      this.name = "John";
      this.isAdmin = false;

      // ...other code for user creation
      // maybe complex logic and statements
      // local variables etc
    };

The constructor can’t be called again, because it is not saved anywhere, just created and called. So this trick aims to encapsulate the code that constructs the single object, without future reuse.

## Dual-syntax constructors: [new.target](https://javascript.info/constructor-new#dual-syntax-constructors-new-target)

## Return from constructors
Usually, constructors do not have a `return` statement. Their task is to write all necessary stuff into `this`, and it automatically becomes the result.

But if there is a `return` statement, then the rule is simple:

* If `return` is called with object, then it is returned instead of this.
* If `return` is called with a primitive, it’s ignored.

In other words, `return` with an object returns that object, in all other cases `this` is returned.

For instance, here return overrides this by returning an object:

    function BigUser() {

      this.name = "John";

      return { name: "Godzilla" };  // <-- returns an object
    }

    alert( new BigUser().name );  // Godzilla, got that object ^^

And here’s an example with an empty return (or we could place a primitive after it, doesn’t matter):

    function SmallUser() {

      this.name = "John";

      return; // finishes the execution, returns this

      // ...
    }

    alert( new SmallUser().name );  // John

Usually constructors don’t have a return statement. Here we mention the special behavior with returning objects mainly for the sake of completeness.

### Omitting parentheses
By the way, we can omit parentheses after new, if it has no arguments:

    let user = new User; // <-- no parentheses
    // same as
    let user = new User();

Omitting parentheses here is not considered a “good style”, but the syntax is permitted by specification.

## Methods in constructor

Using constructor functions to create objects gives a great deal of flexibility. The constructor function may have parameters that define how to construct the object, and what to put in it.

Of course, we can add to this not only properties, but methods as well.

    function User(name) {
      this.name = name;

      this.sayHi = function() {
        alert( "My name is: " + this.name );
      };
    }

    let john = new User("John");

    john.sayHi(); // My name is: John

    /*
    // same as
    john = {
       name: "John",
       sayHi: function() { ... }
    }
    */

## [Tasks](https://javascript.info/constructor-new#tasks): Constructor - New