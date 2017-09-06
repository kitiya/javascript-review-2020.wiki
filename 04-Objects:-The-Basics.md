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




# GARBAGE COLLECTION

# SYMBOL TYPE

# OBJECT METHODS, "THIS"

# OBJECT TO PRIMITIVE CONVERSION

# CONSTRUCTOR, OPERATOR "NEW"
