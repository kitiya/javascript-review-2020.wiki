Contents
1. [Objects](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#objects)
1. [Garbage collection](https://github.com/kitiya/javascript-review/wiki/04-Objects:-The-Basics#garbage-collection)
1. Symbol type
1. Object methods, "this"
1. Object to primitive conversion
1. Constructor, operator "new"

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

## [Tasks](https://javascript.info/object#tasks) - Objects

# [GARBAGE COLLECTION](https://javascript.info/garbage-collection)

## Summary

The main things to know:

* Garbage collection is performed automatically. We cannot force or prevent it.
* Objects are retained in memory while they are reachable.
* Being referenced is not the same as being reachable (from a root): a pack of interlinked objects can become unreachable as a whole.

Modern engines implement advanced algorithms of garbage collection.

# SYMBOL TYPE

# OBJECT METHODS, "THIS"

# OBJECT TO PRIMITIVE CONVERSION

# CONSTRUCTOR, OPERATOR "NEW"
