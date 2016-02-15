### Preface

Most concept of "duck-type" was introduced in ["Home"](https://github.com/js-fullstack/duck-type/wiki/Home) page. Reading ["Getting Started"](https://github.com/js-fullstack/duck-type/wiki/Getting-Started) might be a good beginning to know about the library. This document was intended to show the details about using "duck-type".

Currently, "duck-type" only worked on NodeJS and published as [**npm**](https://www.npmjs.com/package/duck-type) package. You can install it by:
```Bash
npm install duck-type
```
And, import it like below in your code:
```JavaScript
var duck = require('duck-type').instance();
```
Here `duck` was just a variable, you can change it to any variable which you like, but we just use ***"duck"*** to reference it in following document. It is the entry point of our library. `x`,`y`,`z`... will be used as reference variable which need to be verify.

### is, are

#### is
`duck.is` is used to verify the type of single variable. Example:
```JavaScript
  duck(x).is(Number);   // the statement will return true if x a is Number;
```
The "true" will be return if test passed. If test is not passed, the **"Error" will be thrown** in most situation except in ***"mute block"***, we will introduce "mute block" later.

#### are
`duck.are` is used to verify multiple variables. Example:
```JavaScript
  // the statement will return true if x a is Number and y is a String, and z is a Date ;
  duck(x, y, z).are(Number, String, Date);   
```
The behavior of `duck.are` is as same as 'duck.is' 

### Build-In type

The following Build-In was supported:
```JavaScript
  duck(x).is(String);     // both 'hello' or new String('hello') can be passed
  duck(x).is(Number);     // both 1, 1.1 or new Number(1) can be passed
  duck(x).is(Boolean);    // both true, or new Boolean(true) can be passed
  duck(x).is(Date);       // var d = new Date(), d can be passed
  duck(x).is(Array);      // any array will be passed
  duck(x).is(Object);     // any thing except "undefined" can be passed, include {}, new Object(), null,1,'hello',new Date(), even function(){}
  duck(x).is(Function);   // any function can be passed.
  duck(x).is(RegExp);     // both /^\.*$/ or new RegExp('^\.*$') can be passed

```

### Null & undefined

#### NULL
`null` can be verified by `duck.NULL`. Example:
```JavaScript
  duck(x).is(duck.NULL);
```

#### UNDEFINED
`undefined` can be verified by `duck.UNDEFINED`. Example:
```JavaScript
  duck(x).is(duck.UNDEFINED);
```

### Class/Constructor & Prototype 

#### Constructor

In JavaScript, a function can be "Constructor". Example:
```JavaScript
  function Person(name, age) {
    this.name = name || '';
    this.age = age || 10;
  }

  Person.prototype = {
    ...
  }
```
This can be supported in "duck-type". Example:
```JavaScript
  duck(x).is(Person);   //Person is Constructor function
```
In fact, all of build-in type were implemented by Constructor function verify.

#### Prototype

"prototype" was also supported by "duck-type", see details in ***"Operator duck.asPrototype"***

#### Inherited

Inherited in JavaScript could be like this:
```JavaScript
  function Person() { ... }           // constructor of "Person"

  function Student() { ... }          // constructor of "Student"

  Student.prototype = new Person();   // now, "Student" was inherited from "Person"

  var x = new Student();              // x is a instance of "Student" and "Person"
```
It has been supported like:
```JavaScript
  duck(x).is(Student);     // it will be passed;
  duck(x).is(Person);      // it also will be passed;
  duck(x).is(Object);      // it will passed;
```

### Validation function

#### Validation function

We can define a callback function as a validator. For example, we want make sure variable "x" should be positive number:
```JavaScript
  duck(x).is(function(value) {                     // the value of "x" will be passed to parameter "value" when validator function was called.
    return duck(value).is(Number) && value > 0;    // the "true/false" must be return in validator function
  }); 
```
***Comments***
* value will be passed as target object which is waiting for verifying.
* true/false should be return in validator function.
* `duck.is` or `duck.are` can be used in validator function, it will return true if test passed, **BUT**, it will return false if test failure rather than thrown any 'Error', just like in **"mute block"**.

### Array

"duck-type" support "Array" very flexibly, there are three pattern to verify an object is a instance of "Array".

#### Pattern one

```JavaScript
  duck(x).is([]);     // it is as same as duck(x).is(Array);
```

The test will be passed, if x is an instance of Array, don't care whether length of the array or type of each element in the array.

#### Pattern two

```JavaScirpt
  duck(x).is([Number]);  // any type define which we mentioned above can put into here, like duck(x).is(String)
```

This is equivalent of Array definition in 'Java'. The test will be passed if x is an instance of Array, **and** each element of the array must be a Number (empty will also be passed).

#### Pattern three

```JavaScript
  duck(x).is([String, Number, Date]);
```

The test will be passed if "x" is an instance of Array, and the length of the array must great or equals 3, the type of the first element must be a String, the second must be a Number, the third must be a Date.
 
### Object

#### Basic
"duck-type" support Object in **a natural way**, Example:
```JavaScript
  duck(x).is({
    name: String,
    birthday: Date,
    address: String,
    sendEmail: Function
  });
```
See, It's easy to understand, we needn't to design additional grammar. 

**Note:** The test will passed only if the properties declared here must be matched exactly, Including name of properties and type of them. **But**, it doesn't matter if x has others properties of method which not be declared here.
```JavaScirpt
var x = {                       // it can be passed duck type test
  name:'foo',
  birthday: new Date(),
  address: 'somewhere',        
  city: 'New York',             // additional property couldn't cause test failure.
  sendEmail: function() {...},
  sayHello: function() {...}    // additional method couldn't cause test failure.
};
```
```JavaScirpt
var x = {                       // it could not be passed duck type test because missing method "sandEmail"
  name:'foo',
  birthday: new Date(),
  address: 'somewhere, US'
};
```
That is so-call **"duck type test"**.

#### Nest Object

Complicated Object Structure was supported, for example:

```JavaScript
  duck(x).is({
    name: {                     // property "name" is a "Nest Object" declaration.
      first: String,
      last: String
    },
    email: String,
    skills: [{                  // property "skills" is Array declaration. Each element of it is also a "Next Object" declaration
      name:String,
      Level:String
    }]
  }); 
```

### Type define & Inline validation

#### Inline validation

All of examples above, `duck(x).is(...)` validate type/structure of x directly, we call them **"Inline validation"**.

#### Type define

Relative to **"Inline validation"**, we also can **"Predefine Type"**, then reuse them when verifying. 

`duck.type` is used to define a new **"type"**. Example:
```JavaScript
  duck.type('Person', {
    name: String,
    age: Number,
    birthday: Date,
    sayHello: Function
  })
```
Here, we defined a "duck type" named "Person", and an object can be seen as a "Person" is it has properties "name", "age", "birthday", and types of them must be "String", "Number", "Date", and it also must have method named "sayHello"   

After type define, we can reference it by **"duck.XXX"**, "XXX" was name of type, for example continue above:
```JavaScript
  duck(x).is(duck.Person);
```

There is a **convention** when naming type in "duck-type", the name of type must be a legal variable in JavaScript, and first character must be a **capital letter**

**"Validator function"** can also be defined as a "Type"
```JavaScript
  duck.type('Integer', function() {
    return duck(value).is(Number) &&
      value % 1 === 0 &&
      value >= -2147483648 && value <= 2147483647
  }); 
```
Know, we can use it like:

```JavaScript
  duck(x).is(duck.Integer);
```

#### Alias

Alias was also supported by `duck.type`
```JavaScript
  duck.type('Double',Number);
```
Here, "Double" was alias of Number. 

#### Reuse Definition
"Type" which already defined can be used when we define new "type", for example, if ***"duck.Ineger"*** have been defined already (see example above):
```JavaScript
  duck.type('Person',{
    id: duck.Integer,     // here, we reuse Integer which we have defined before
    name: String
    ...
  });
```

For another example, "Skill" was a type:
```JavaScript
  duck.type('Skill',{
    name: String,
    level: duck.Integer    // here, we reuse Integer which we have defined before
  });
```
Then, we can reuse definition of "Skill" like:
```JavaScript
  duck.type('Person',{
    id: duck.Integer,      // here, we reuse Integer which we have defined before
    name: String
    ...
    skills:[duck.Skill]    // here, we reuse Skill which we have defined before
  });
```

Base on this, we can build up reusable "Type" in our program.

#### Partially

In some scenario, we have defined a "Big" type already, for example:
```JavaScript
  duck.type('Person',{
    name: {                     // property "name" is a "Nest Object" declaration.
      first: String,
      last: String
    },
    email: String,
    skills: [{                  // property "skills" is Array declaration. Each element of it is also a "Next Object" declaration
      name:String,
      Level:String
    }]
  });
```

But what we deal with in current program is just a part of "Person", for example, name of "Person":
```JavaScript
  duck(x).is(duck.Person.name)   // thus, "first: String" and "last: String" are required properties of x. 
```
We call verification like this **"Partially"**. It is useful when we deal with "Type" which defined by other team.

We can define new "Type" even base on **"Partially"**, for example:
```JavaScript
  duck.type('Contact',{
    id: duck.Ineger,               // here, we reuse Integer which we have defined before
    userName: duck.Person.name,    // here, we partially reuse Person, property name 
    mail: duck.Person.email        // here, we partially reuse Person, property email
  });
```

### Operator


#### and

#### or

#### validator

#### asPrototype

Sometimes, the object was create from a prototype object, like:
```JavaScript
  var Person = {                     // here, "Person" is prototype object
    name : '',
    age: 10
  }

  var x = Object.create(Person);    // here, "x" is created by prototype "Person"
```

`duck.asPrototype` was designed as to verify prototype. Example:
```JavaScript
  duck(x).is(duck.asPrototype(Person));
``` 

#### optional

#### nullable

#### parameterize

### Mute

### mute(function)

### mute(true/false)

### Mock

### Mock with validation function
 
### Instance & bind 

#### exports with node module