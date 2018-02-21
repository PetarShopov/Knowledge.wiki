# Introduction 

Object-Oriented Programming (OOP) can be a great way to organize your projects. Introduced with ES6, the javascript class syntax makes OOP easier.

Before the class syntax was available, if you wanted to do OOP you would need to use a constructor function.
```
function Dog (name) {
   this.name = name;
}

var fido = new Dog('Fido');

console.log(fido.name); // 'Fido'
```
This worked well, until you wanted to add inheritance or someone forgot to use the new keyword when using the function.

The ES6 syntax is a little more verbose, but not that different.
```
class Dog {
    constructor (name) {
        this.name = name;
    }
}
```
# Constructors
The constructor method is special, and it solves the first problem. Its job is to initialize an instance to a valid state, and it will be called automatically so we can’t forget to initialize our objects.

# Keep Data Private
We try to design our classes so that their state is guaranteed to be valid. We provide a constructor that creates only valid values, and we design methods that also always leave behind only valid values. But as long as we leave the data of our classes accessible to everyone, someone will mess it up. We protect against this by keeping the data inaccessible except through the functions we supply.

**TIP**: Keeping data private to protect it is called “encapsulation”.

### Privacy with Conventions

Unfortunately, private object properties don’t exist in JavaScript. We have to fake them. The most common way to do that is to adhere to a simple convention: If a property name is prefixed with an underscore (or, less commonly, suffixed with an underscore), then it should be treated as non-public. We used this approach in the earlier code example. Generally this simple convention works, but the data is technically still accessible to everyone, so we have to rely on our own discipline to do the right thing.

### Privacy with Privileged Methods

The next most common way to fake private object properties is to use ordinary variables in the constructor, and capture them in closures. This trick gives us truly private data that is inaccessible to the outside. But to make it work, our class’s methods would themselves need to be defined in the constructor and attached to the instance.
```
class SimpleDate {
  constructor(year, month, day) {
    // Check that (year, month, day) is a valid date
    // ...

    // If it is, use it to initialize "this" date's ordinary variables
    let _year = year;
    let _month = month;
    let _day = day;

    // Methods defined in the constructor capture variables in a closure
    this.addDays = function(nDays) {
      // Increase "this" date by n days
      // ...
    }

    this.getDay = function() {
      return _day;
    }
  }
}
```

### Privacy with Symbols

Symbols are a new feature to JavaScript, and they give us another way to fake private object properties. Instead of underscore property names, we could use unique symbol object keys, and our class can capture those keys in a closure. But there’s a leak. Another new feature to JavaScript is `Object.getOwnPropertySymbols`, and it allows the outside to access the symbol keys we tried to keep private.
```
let SimpleDate = (function() {
  let _yearKey = Symbol();
  let _monthKey = Symbol();
  let _dayKey = Symbol();

  class SimpleDate {
    constructor(year, month, day) {
      // Check that (year, month, day) is a valid date
      // ...

      // If it is, use it to initialize "this" date
      this[_yearKey] = year;
      this[_monthKey] = month;
      this[_dayKey] = day;
    }

    addDays(nDays) {
      // Increase "this" date by n days
      // ...
    }

    getDay() {
      return this[_dayKey];
    }
  }

  return SimpleDate;
}());
```

### Privacy with Weak Maps 

Weak maps are also a new feature to JavaScript. We can store private object properties in key/value pairs using our instance as the key, and our class can capture those key/value maps in a closure.
```
let SimpleDate = (function() {
  let _years = new WeakMap();
  let _months = new WeakMap();
  let _days = new WeakMap();

  class SimpleDate {
    constructor(year, month, day) {
      // Check that (year, month, day) is a valid date
      // ...

      // If it is, use it to initialize "this" date
      _years.set(this, year);
      _months.set(this, month);
      _days.set(this, day);
    }

    addDays(nDays) {
      // Increase "this" date by n days
      // ...
    }

    getDay() {
      return _days.get(this);
    }
  }

  return SimpleDate;
}());
```
### Other Access Modifiers

There are other levels of visibility besides “private” that you’ll find in other languages, such as “protected”, “internal”, “package private”, or “friend”. JavaScript still doesn’t give us a way to enforce those other levels of visibility. If you need them, you’ll have to rely on conventions and self discipline.

# Referring to the Current Object

Look again at `getDay()`. It doesn’t specify any parameters, so how does it know the object for which it was called? When a function is called as a method using the object.function notation, there is an implicit argument that it uses to identify the object, and that implicit argument is assigned to an implicit parameter named this. To illustrate, here’s how we would send the object argument explicitly rather than implicitly.
```
// Get a reference to the "getDay" function
let getDay = SimpleDate.prototype.getDay;

getDay.call(today); // "this" will be "today"
getDay.call(tomorrow); // "this" will be "tomorrow"

tomorrow.getDay(); // same as last line, but "tomorrow" is passed implicitly
```

# Methods

### Prototype Methods

Prototype methods are methods that are attached to instances of a class. ES6 makes adding methods to our classes easier and more readable.

With constructor functions, we would have to modify the prototype of our function directly.
```
function Dog (name) {
  this.name = name;
}
    
Dog.prototype.sayHi = function () {
  return 'woof';
}
```
With ES6 classes, we can add the method definition directly in the class declaration.
```
class Dog {
   constructor (name) {
     this.name = name;
   }
    
   sayHi () {
     return 'woof';
   }
}
```

### Static methods

Static methods are methods which are added to the class itself and are not attached to instances of the class.
```
class Dog {
   constructor (name) {
      this.name = name;
   }
    
   static isDog (animal) {
      return Object.getPrototypeOf(animal).constructor.name === this.name;
   }
}
    
var fido = new Dog('Fido');
    
fido.isDog; // undefined
    
Dog.isDog(fido); // true
```

# New Keyword Protection!

As mentioned before, constructor functions work pretty well. One instance where you can run into trouble though is if the function is invoked without the new keyword. When this happens instead of creating a new object the function behaves like a regular function and adds the properties to the global object–in browsers this would be window.
```
function Dog (name) {
  this.name = name;
}
    
// missing new keyword
var fido = Dog('Fido');
    
console.log(fido); // undefined :(
console.log(window.name); // 'Fido' :(
```
One nice feature of ES6 classes is the constructor function will only be invoked when using the new keyword.
```
class Dog {
   constructor (name) {
      this.name = name;
   }
}
    
var fido = Dog('Fido');  // Class constructor Dog cannot be invoked without 'new'
```

# Get & Set

ES6 classes brings a new syntax for getters and setters on object properties. Get and set allows us to run code on the reading or writing of a property. ES5 had getters and setters as well but was not widely used because of older IE browsers. ES5 getters and setters did not have as nice of a syntax that ES6 brings us. So lets create a get and set for our name property.
```
// ES6 get and set
class Person {
    constructor(name) {
        this._name = name;
    }
  
    get name() {
        return this._name.toUpperCase();
    }
  
    set name(newName) {
        this._name = newName;   // validation could be checked here such as only allowing non numerical values
    }
  
    walk() {
        console.log(this._name + ' is walking.');
    }
}
         
let bob = new Person('Bob');
console.log(bob.name);  // Outputs 'BOB'
```
In our class above we have a getter and setter for our name property. We use ‘_’ convention to create a backing field to store our name property. With out this every time get or set is called it would cause a stack overflow. The get would be called and which would cause the get to be called again over and over causing a infinite loop.

Something to note is that our backing field this._name is not private. Someone could still access bob._name and retrieve the property. To achieve private state on objects you would use ES6 symbol and module to create true encapsulation and private state. Private methods can be created using module or traditional closures using an IIFE. Private properties and functions using symbols and modules will be covered in a follow up post.

# Inheritance

Another nice feature of ES6 classes is that they make inheritance much easier.

With constructor functions, there were a few manual steps that had to be taken to properly implement inheritance.
```
function Pet (name) {
  this.name = name;
}
    
function Dog (name, tricks) {
  // invoke the Pet constructor function passing in our newly created this object 
  // and any required parameters
  Pet.call(this, name);
    
  // add additional parameters
  this.tricks = tricks;
}
    
// inherit the parent's prototype functions
Dog.prototype = Object.create(Pet.prototype);
    
// reset our child class constructor function
Dog.prototype.constructor = Dog;
```
ES6 classes make inheritance much easier. We no longer have to manually copy the parent class's prototype functions and reset the child class's constructor.
```
// create parent class
class Pet {
    constructor(name) {
        this.name = name;
    }
}

// create child class and extend our parent class
class Dog extends Pet {
    constructor(name, tricks) {
        // invoke our parent constructor function passing in any required parameters
        super(name);

        this.tricks = tricks;
    }
}
```
# More than Sugar
JavaScript’s class syntax is often said to be syntactic sugar, and in a lot of ways it is, but there are also real differences—things we can do with ES6 classes that we couldn’t with ES5.

## Static Properties Are Inherited

ES5 didn’t let us create true inheritance between constructor functions. Object.create could create an ordinary object but not a function object. We faked inheritance of static properties by manually copying them. Now with ES6 classes, we get a real prototype link between a subclass constructor function and the superclass constructor.
```
// ES5
function B() {}
B.f = function () {};

function D() {}
D.prototype = Object.create(B.prototype);

D.f(); // error

// ES6
class B {
  static f() {}
}

class D extends B {}

D.f(); // ok
```

## Built-in Constructors Can Be Subclassed

Some objects are “exotic” and don’t behave like ordinary objects. Arrays, for example, adjust their `length` property to be greater than the largest integer index. In ES5, when we tried to subclass `Array`, the `new` operator would allocate an ordinary object for our subclass, not the exotic object of our superclass.
```
// ES5
function D() {
  Array.apply(this, arguments);
}
D.prototype = Object.create(Array.prototype);

var d = new D();
d[0] = 42;

d.length; // 0 - bad, no array exotic behavior
```

## ES6 classes fixed this by changing when and by whom objects are allocated. In ES5, objects were allocated before invoking the subclass constructor, and the subclass would pass that object to the superclass constructor. Now with ES6 classes, objects are allocated before invoking the superclass constructor, and the superclass makes that object available to the subclass constructor. This lets `Array` allocate an exotic object even when we invoke `new` on our subclass.
```
// ES6
class D extends Array {}

let d = new D();
d[0] = 42;

d.length; // 1 - good, array exotic behavior
```

## Miscellaneous

There’s a small assortment of other, probably less significant differences. Class constructors can’t be function-called. This protects against forgetting to invoke constructors with `new`. Also, a class constructor’s `prototype` property can’t be reassigned. This may help JavaScript engines optimize class objects. And finally, class methods don’t have a `prototype` property. This may save memory by eliminating unnecessary objects.

# Using New Features in Imaginative Ways
Many of the features described here and in other SitePoint articles are new to JavaScript, and the community is experimenting right now to use those features in new and imaginative ways.

## Multiple Inheritance with Proxies
One such experiment uses proxies, a new feature to JavaScript, to implement multiple inheritance. JavaScript’s prototype chain allows only single inheritance. Objects can delegate to only one other object. Proxies give us a way to delegate property accesses to multiple other objects.
```
let transmitter = {
  transmit() {}
};

let receiver = {
  receive() {}
};

// Create a proxy object that intercepts property accesses and forwards to each parent,
// returning the first defined value it finds
let inheritsFromMultiple = new Proxy([transmitter, receiver], {
  get: function(proxyTarget, propertyKey) {
    const foundParent = proxyTarget.find(parent => parent[propertyKey] !== undefined);
    return foundParent && foundParent[propertyKey];
  }
});

inheritsFromMultiple.transmit(); // works
inheritsFromMultiple.receive(); // works
```
Can we expand this to work with classes? A class’s prototype could be a proxy that forwards property access to multiple other prototypes. The JavaScript community is working on this right now. Can you figure it out? Join the discussion and share your ideas.

# Multiple Inheritance with Class Factories

Another approach the JavaScript community has been experimenting with is generating classes on demand that extend a variable superclass. Each class still has only a single parent, but we can chain those parents in interesting ways.
```
function makeTransmitterClass(Superclass = Object) {
  return class Transmitter extends Superclass {
    transmit() {}
  };
}

function makeReceiverClass(Superclass = Object) {
  return class Receiver extends Superclass 
    receive() {}
  };
}

class InheritsFromMultiple extends makeTransmitterClass(makeReceiverClass()) {}

let inheritsFromMultiple = new InheritsFromMultiple();

inheritsFromMultiple.transmit(); // works
inheritsFromMultiple.receive(); // works
```

# Final thoughts

In closing, ES6 classes provide an easy way to write object-oriented style javascript. When comparing to the options we had with ES5 and earlier, ES6 classes provide a clean and concise way to write object-oriented JavaScript.