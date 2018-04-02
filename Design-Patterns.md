You may know a framework/library like ReactJS, Angular, or jQuery, but do you know why they exist? What problems they solve? What design pattern it’s using? Design patterns are very important to learn and I think it’s something many self-taught developers skip over. So, what is a design pattern? What do they do? How do I use them? Why are they good to use?

## What is a design pattern, and why use one?

In software engineering, a software design pattern is a general reusable solution to a commonly occurring problem within a given context in software design. It is not a finished design that can be transformed directly into source or machine code. It is a description or template for how to solve a problem that can be used in many different situations. Design patterns are formalized best practices that the programmer can use to solve common problems when designing an application or system.

A design pattern is a proven reusable way to solve a problem. This doesn’t include obvious things like using a for loop to iterate over arrays. No, it’s for the more complex problems that usually come with large apps.

Some benefits of using a design pattern:

* No reinventing the wheel (be lazy => good programmer)
* Common language among a team of developers
* You look cool and professional
* If you’re self taught you could really gain an edge over your competition
* You’ll see these patterns in every language

## Types of patterns and some examples

### Creational: Creating new objects

1. Constructor -> Prototype Design Pattern and Revealing Prototype Pattern
1. Module -> Revealing Module Pattern
1. Factory
1. Singleton

### Structural: The structure of the objects

1. Decorator
1. Facade

### Behavioral: How objects relate to each other and work

1. Observer
1. Publish/Subscribe
1. Mediator
1. Command

## Creational Patterns:
These patterns are used to create new objects.

### Constructor -> Prototype Design Pattern
Use to create new objects with their own scope. Any JavaScript developer has either seen the keyword prototype, confused by the prototypical inheritance, or implemented prototypes in their code. The Prototype design pattern relies on the JavaScript prototypical inheritance. The prototype model is used mainly for creating objects in performance-intensive situations.

The objects created are clones (shallow clones) of the original object that are passed around. One use case of the prototype pattern is performing an extensive database operation to create an object used for other parts of the application. If another process needs to use this object, instead of having to perform this substantial database operation, it would be advantageous to clone the previously created object.

This UML describes how a prototype interface is used to clone concrete implementations.

To clone an object, a constructor must exist to instantiate the first object. Next, by using the keyword prototype variables and methods bind to the object's structure. 
```js
// Constructor Pattern //
// Use to create new objects with their own scope.
var Person = function(name, age, favFood) {
  this.name = name;
  this.age = age;
  this.favFood = favFood;
};
// prototype lets all instances of Person point to it
// without duplicating the function
Person.prototype.greet = function() {
  console.log(`Hello, my name is ${this.name}, I'm ${this.age} years old, and my favorite food is ${this.favFood}`);
};
// new creates an object {} and passes "this" to the constructor
// the constructor sets the values on that object and returns it
var bob = new Person('Bob', 22, 'Chicken');
bob.greet(); // Hello, my name is Bob, I'm 22 years old, and my favorite food is Chicken
// ES6 / ES2015 Classes
class Vehicle {
  constructor(type, color) {
    this.type = type;
    this.color = color;
  }
  getSpecs() {
    console.log(`Type: ${this.type}, Color: ${this.color}`);
  }
};
var someTruck = new Vehicle('Truck', 'red');
someTruck.getSpecs();
```

### Revealing Prototype Pattern
Similar to Module pattern, the Prototype pattern also has a revealing variation. The Revealing Prototype Pattern provides encapsulation with public and private members since it returns an object literal.

Since we are returning an object, we will prefix the prototype object with a function. By extending our example above, we can choose what we want to expose in the current prototype to preserve their access levels:
```js
var TeslaModelS = function() {
  this.numWheels    = 4;
  this.manufacturer = 'Tesla';
  this.make         = 'Model S';
}

TeslaModelS.prototype = function() {

  var go = function() {
    // Rotate wheels
  };

  var stop = function() {
    // Apply brake pads
  };

  return {
    pressBrakePedal: stop,
    pressGasPedal: go
  }

}();
```
Note how the functions stop and go will be shielded from the returning object due to being outside of returned object's scope. Since JavaScript natively supports prototypical inheritance, there is no need to rewrite underlying features.

### Module
JavaScript modules are the most prevalently used design patterns for keeping particular pieces of code independent of other components. This provides loose coupling to support well-structured code.Use to encapsulate methods providing access only to the things you want.

For those that are familiar with object-oriented languages, modules are JavaScript "classes". One of the many advantages of classes is encapsulation - protecting states and behaviors from being accessed from other classes. The module pattern allows for public and private (plus the lesser-know protected and privileged) access levels.

Modules should be Immediately-Invoked-Function-Expressions (IIFE) to allow for private scopes - that is, a closure that protect variables and methods (however, it will return an object instead of a function). This is what it looks like:
```js
(function() {

    // declare private variables and/or functions

    return {
      // declare public variables and/or functions
    }

})();
```
Here we instantiate the private variables and/or functions before returning our object that we want to return. Code outside of our closure is unable to access these private variables since it is not in the same scope. Let's take a more concrete implementation:
```js
var HTMLChanger = (function() {
  var contents = 'contents'

  var changeHTML = function() {
    var element = document.getElementById('attribute-to-change');
    element.innerHTML = contents;
  }

  return {
    callChangeHTML: function() {
      changeHTML();
      console.log(contents);
    }
  };

})();

HTMLChanger.callChangeHTML();       // Outputs: 'contents'
console.log(HTMLChanger.contents);  // undefined
```
Notice that callChangeHTML binds to the returned object and can be referenced within the HTMLChanger namespace. However, when outside the module, contents are unable to be referenced.

### Revealing Module Pattern
A variation of the module pattern is called the Revealing Module Pattern. The purpose is to maintain encapsulation and reveal certain variables and methods returned in an object literal. The direct implementation looks like this:
```js
var Exposer = (function() {
  var privateVariable = 10;

  var privateMethod = function() {
    console.log('Inside a private method!');
    privateVariable++;
  }

  var methodToExpose = function() {
    console.log('This is a method I want to expose!');
  }

  var otherMethodIWantToExpose = function() {
    privateMethod();
  }

  return {
      first: methodToExpose,
      second: otherMethodIWantToExpose
  };
})();

Exposer.first();        // Output: This is a method I want to expose!
Exposer.second();       // Output: Inside a private method!
Exposer.methodToExpose; // undefined
```
Although this looks much cleaner, an obvious disadvantage is unable to reference the private methods. This can pose unit testing challenges. Similarly, the public behaviors are non-overridable.

### Factory
Use to simplify object creation, easily generate instances of objects, doesn’t require constructor
```js
// Factory Pattern //
// some constructors for our factory
function Cat(options) {
  this.sound = 'Meow';
  this.name = options.name;
}
function Dog(options) {
  this.sound = 'Rawr';
  this.name = options.name;
}
// Animal Factory
function AnimalFactory() {}
// Type is Cat by default
AnimalFactory.prototype.animalType = Cat;
// method to create new animals
AnimalFactory.prototype.createAnimal = function(options) {
  switch(options.animalType) {
    case "cat":
      this.animalType = Cat;
      break;
    case "dog":
      this.animalType = Dog;
      break;
    default:
      this.animalType = Cat;
      break;
                           }
return new this.animalType(options);
}
var animalFactory = new AnimalFactory();
var doge = animalFactory.createAnimal({
  animalType: 'dog',
  name: 'Doge'
});
var snowball = animalFactory.createAnimal({name: 'Snowball'});
console.log(doge instanceof Dog); // true
console.log(doge); // outputs doge as cat object
console.log(snowball instanceof Cat); // true
console.log(snowball); // outputs snowball as cat object
```

### Singleton
Use for restricting to a single instance of an object

A Singleton only allows for a single instantiation, but many instances of the same object. The Singleton restricts clients from creating multiple objects, after the first object created, it will return instances of itself.

Finding use cases for Singletons is difficult for most who have not yet used it prior. One example is using an office printer. If there are ten people in an office, and they all use one printer, ten computers share one printer (instance). By sharing one printer, they share the same resources.
```js
var printer = (function () {

  var printerInstance;

  function create () {

    function print() {
      // underlying printer mechanics
    }

    function turnOn() {
      // warm up
      // check for paper
    }

    return {
      // public + private states and behaviors
      print: print,
      turnOn: turnOn
    };
  }

  return {
    getInstance: function() {
      if(!printerInstance) {
        printerInstance = create();
      }
      return printerInstance;
    }
  };

  function Singleton () {
    if(!printerInstance) {
      printerInstance = intialize();
    }
  };

})();
```

The create method is private because we do not want the client to access this, however, notice that the getInstance method is public. Each officer worker can generate a printer instance by interacting with the getInstance method, like so:
```js
var officePrinter = printer.getInstance();
```
In AngularJS, Singletons are prevalent, the most notable being services, factories, and providers. Since they maintain state and provides resource accessing, creating two instances defeats the point of a shared service/factory/provider.

Race conditions occur in multi-threaded applications when more than one thread tries to access the same resource. Singletons are susceptible to race conditions, such that if no instance were initialized first, two threads could then create two objects instead of returning and instance. This defeats the purpose of a singleton. Therefore, developers must be privy to synchronization when implementing singletons in multithreaded applications.

## Structural Patterns:
How objects are made up and relationships between objects. Extends functionality or simplify functionality.

### Decorator
Use to add new functionality to an object (Extends functionality)
```js
// Decorator Pattern //
// basic person constructor
var Person = function (name) {
  this.name = name;
}
Person.prototype.greet = function () {
  console.log(`Hello, my name is ${this.name}`);
}
var uniqueBob = new Person('Bob');
// can add on to it without changing Person
uniqueBob.hobbies = ['Cooking', 'Running'];
uniqueBob.greet = function() {
  Person.prototype.greet.call(this);
  console.log('My hobbies are: ', this.hobbies);
};
uniqueBob.greet();
// another way
var CoolPerson = function(name, catchPhrase) {
  Person.call(this, name);
  this.catchPhrase = catchPhrase;
};
// include the prototypes from Person
CoolPerson.prototype = Object.create(Person.prototype);
// change the prototype
CoolPerson.prototype.greet = function() {
  Person.prototype.greet.call(this);
  console.log(this.catchPhrase);
};
var coolDude = new CoolPerson('Jeff', 'Aaaayyy');
console.log(coolDude);
coolDude.greet();
```

### Facade
Use to provide a simple interface (Simplifies functionality, like jQuery)
```js
// Facade Pattern //
// abstract away from some complex/messy stuff
var $ = function ( target ) {
  return new MemeQuery( target );
};
function MemeQuery ( target ) {
  this.target = document.querySelector(target);
}
MemeQuery.prototype.html = function(html) {
  this.target.innerHTML = html;
  return this; 
};
// so all we see and use is $
$('#myParagraph').html('Meeemee').html('Some JS design patterns');
// ok maybe that's not the best example..
// just go look at jQuery source it has lots of examples of facade
// It's just abstracting away from what you're doing to make it simpler and easier to use
```

## Behavioral Patterns
Responsibilities between objects and how they communicate

### Observer
Allows objects to watch an object and be notified of changes (like an event emitter). There are many times when one part of the application changes, other parts needs to be updated. In AngularJS, if the $scope object updates, an event can be triggered to notify another component. The observer pattern incorporates just that - if an object is modified it broadcasts to dependent objects that a change has occurred.

Another prime example is the model-view-controller (MVC) architecture; The view updates when the model changes. One benefit is decoupling the view from the model to reduce dependencies.

As shown in the UML diagram, the necessary objects are the subject, observer, and concrete objects. The subject contains references to the concrete observers to notify for any changes. The Observer object is an abstract class that allows for the concrete observers to implements the notify method.

Let's take a look at an AngularJS example that encompasses the observer pattern through event management.
```js
// Controller 1
$scope.$on('nameChanged', function(event, args) {
    $scope.name = args.name;
});

...

// Controller 2
$scope.userNameChanged = function(name) {
    $scope.$emit('nameChanged', {name: name});
};
```
With the observer pattern, it is important to distinguish the independent object or the subject.

It is important to note that although the observer pattern does offer many advantages, one of the disadvantages is a significant drop in performance as the number of observers increased. One of the most notorious observers is watchers. In AngularJS, we can watch variables, functions, and objects. The $$digest cycle runs and notifies each of the watchers with the new values whenever a scope object is modified.

We can create our own Subjects and Observers in JavaScript. Let's see how this is implemented:
```js
var Subject = function() {
  this.observers = [];

  return {
    subscribeObserver: function(observer) {
      this.observers.push(observer);
    },
    unsubscribeObserver: function(observer) {
      var index = this.observers.indexOf(observer);
      if(index > -1) {
        this.observers.splice(index, 1);
      }
    },
    notifyObserver: function(observer) {
      var index = this.observers.indexOf(observer);
      if(index > -1) {
        this.observers[index].notify(index);
      }
    },
    notifyAllObservers: function() {
      for(var i = 0; i < this.observers.length; i++){
        this.observers[i].notify(i);
      };
    }
  };
};

var Observer = function() {
  return {
    notify: function(index) {
      console.log("Observer " + index + " is notified!");
    }
  }
}

var subject = new Subject();

var observer1 = new Observer();
var observer2 = new Observer();
var observer3 = new Observer();
var observer4 = new Observer();

subject.subscribeObserver(observer1);
subject.subscribeObserver(observer2);
subject.subscribeObserver(observer3);
subject.subscribeObserver(observer4);

subject.notifyObserver(observer2); // Observer 2 is notified!

subject.notifyAllObservers();
// Observer 1 is notified!
// Observer 2 is notified!
// Observer 3 is notified!
// Observer 4 is notified!
```

### Publish/Subscribe
The Publish/Subscribe pattern, however, uses a topic/event channel that sits between the objects wishing to receive notifications (subscribers) and the object firing the event (the publisher). This event system allows code to define application-specific events that can pass custom arguments containing values needed by the subscriber. The idea here is to avoid dependencies between the subscriber and publisher.

This differs from the Observer pattern since any subscriber implementing an appropriate event handler to register for and receive topic notifications broadcast by the publisher.

Many developers choose to aggregate the publish/subscribe design pattern with the observer though there is a distinction. Subscribers in the publish/subscribe pattern are notified through some messaging medium, but observers are notified by implementing a handler similar to the subject.

In AngularJS, a subscriber 'subscribes' to an event using $on('event', callback), and a publisher 'publishes' an event using $emit('event', args) or $broadcast('event', args).

### Mediator
One object controls communication between objects so objects don’t connect to each other directly
```
// Mediator Pattern //
// You can write a mediator using a single line of code:
var mediator = {};
// https://addyosmani.com/resources/essentialjsdesignpatterns/book/#mediatorpatternjavascript
```

### Command
Encapsulates calling of a method into a single object
```js
// Command Pattern //
// example from:
// https://addyosmani.com/resources/essentialjsdesignpatterns/book/#commandpatternjavascript
(function(){
  var carManager = {
// request information
    requestInfo: function( model, id ){
      return "The information for " + model + " with ID " + id + " is foobar";
    },
// purchase the car
    buyVehicle: function( model, id ){
      return "You have successfully purchased Item " + id + ", a " + model;
    },
// arrange a viewing
    arrangeViewing: function( model, id ){
      return "You have successfully booked a viewing of " + model + " ( " + id + " ) ";
    }
};
})();
carManager.execute = function ( name ) {
  return carManager[name] && carManager[name].apply( carManager, [].slice.call(arguments, 1) );
};
carManager.execute( "arrangeViewing", "Ferrari", "14523" );
carManager.execute( "requestInfo", "Ford Mondeo", "54323" );
```

## Conclusion
Design patterns are frequently used in larger applications, though to understand where one might be advantageous over another, comes with practice.

Before building any application, you should thoroughly think about each actor and how they interact with one another. After reviewing some of design patterns, you should be able to identify these patterns and use them in the wild.
