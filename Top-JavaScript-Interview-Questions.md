### Q1: What is Coercion in JavaScript?
In JavaScript conversion between different two build-in types called coercion. Coercion comes in two forms in JavaScript: explicit and implicit.

Here's an example of explicit coercion:
```js
var a = "42";
var b = Number( a );
a;              // "42"
b;              // 42 -- the number!
```
And here's an example of implicit coercion:
```js
var a = "42";
var b = a * 1;  // "42" implicitly coerced to 42 here
a;              // "42"
b;              // 42 -- the number!
```

### Q2: What is Scope in JavaScript?
In JavaScript, each function gets its own scope. Scope is basically a collection of variables as well as the rules for how those variables are accessed by name. Only code inside that function can access that function's scoped variables.

A variable name has to be unique within the same scope. A scope can be nested inside another scope. If one scope is nested inside another, code inside the innermost scope can access variables from either scope.

### Q3: Explain equality in JavaScript
JavaScript has both strict and type–converting comparisons:

* Strict comparison (e.g., ===) checks for value equality without allowing coercion
* Abstract comparison (e.g. ==) checks for value equality with coercion allowed
```js
var a = "42";
var b = 42;
a == b;         // true
a === b;        // false
```
Some simple equality rules:

* If either value (aka side) in a comparison could be the true or false value, avoid == and use ===.
* If either value in a comparison could be of these specific values (0, "", or [] -- empty array), avoid == and use ===.
* In all other cases, you're safe to use ==. Not only is it safe, but in many cases it simplifies your code in a way that improves readability.

### Q4: Explain what a callback function is and provide a simple example.
A callback function is a function that is passed to another function as an argument and is executed after some operation has been completed. Below is an example of a simple callback function that logs to the console after some operations have been completed.
```js
function modifyArray(arr, callback) {
  // do something to arr here
  arr.push(100);
  // then execute the callback function that was passed
  callback();
}

var arr = [1, 2, 3, 4, 5];

modifyArray(arr, function() {
  console.log("array has been modified", arr);
});
```

### Q5: What does "use strict" do?
The use strict literal is entered at the top of a JavaScript program or at the top of a function and it helps you write safer JavaScript code by throwing an error if a global variable is created by mistake. For example, the following program will throw an error:
```js
function doSomething(val) {
  "use strict"; 
  x = val + 10;
}
```
It will throw an error because x was not defined and it is being set to some value in the global scope, which isn't allowed with use strict The small change below fixes the error being thrown:
```js
function doSomething(val) {
  "use strict"; 
  var x = val + 10;
}
```

### Q6: Explain Null and Undefined in JavaScript
JavaScript (and by extension TypeScript) has two bottom types: null and undefined. They are intended to mean different things:

* Something hasn't been initialized : undefined.
* Something is currently unavailable: null.

### Q7: Write a function that would allow you to do this.
```js
var addSix = createBase(6);
addSix(10); // returns 16
addSix(21); // returns 27
```
You can create a closure to keep the value passed to the function **createBase **even after the inner function is returned. The inner function that is being returned is created within an outer function, making it a closure, and it has access to the variables within the outer function, in this case the variable **baseNumber**.
```js
function createBase(baseNumber) {
  return function(N) {
    // we are referencing baseNumber here even though it was declared
    // outside of this function. Closures allow us to do this in JavaScript
    return baseNumber + N;
  }
}

var addSix = createBase(6);
addSix(10);
addSix(21);
```

### Q8: Explain Values and Types in JavaScript
JavaScript has typed values, not typed variables. The following built-in types are available:

* string
* number
* boolean
* null and undefined
* object
* symbol (new to ES6)

### Q9: Explain event bubbling and how one may prevent it
Event bubbling is the concept in which an event triggers at the deepest possible element, and triggers on parent elements in nesting order. As a result, when clicking on a child element one may exhibit the handler of the parent activating.

One way to prevent event bubbling is using event.stopPropagation() or event.cancelBubble on IE < 9.

### Q10: What is IIFEs (Immediately Invoked Function Expressions)?
It’s an Immediately-Invoked Function Expression, or IIFE for short. It executes immediately after it’s created:
```js
(function IIFE(){
    console.log( "Hello!" );
})();
// "Hello!"
```
This pattern is often used when trying to avoid polluting the global namespace, because all the variables used inside the IIFE (like in any other normal function) are not visible outside its scope.

### Q11: What is “closure” in javascript? Provide an example?
A closure is a function defined inside another function (called parent function) and has access to the variable which is declared and defined in parent function scope.

The closure has access to variable in three scopes:

* Variable declared in his own scope
* Variable declared in parent function scope
* Variable declared in global namespace
```js
var globalVar = "abc";

// Parent self invoking function
(function outerFunction (outerArg) { // begin of scope outerFunction
  // Variable declared in outerFunction function scope
  var outerFuncVar = 'x';    
  // Closure self-invoking function
  (function innerFunction (innerArg) { // begin of scope innerFunction
    // variable declared in innerFunction function scope
    var innerFuncVar = "y";
    console.log(         
      "outerArg = " + outerArg + "\n" +
      "outerFuncVar = " + outerFuncVar + "\n" +
      "innerArg = " + innerArg + "\n" +
      "innerFuncVar = " + innerFuncVar + "\n" +
      "globalVar = " + globalVar);
  // end of scope innerFunction
  })(5); // Pass 5 as parameter
// end of scope outerFunction
})(7); // Pass 7 as parameter
/*
outerArg = 7
outerFuncVar = x
innerArg = 5
innerFuncVar = y
globalVar = abc
*/
```
innerFunction is closure which is defined inside outerFunction and has access to all variable which is declared and defined in outerFunction scope. In addition to this function defined inside function as closure has access to variable which is declared in global namespace.

### Q12: How would you create a private variable in JavaScript?
To create a private variable in JavaScript that cannot be changed you need to create it as a local variable within a function. Even if the function is executed the variable cannot be accessed outside of the function. For example:
```js
function func() {
  var priv = "secret code";
}
console.log(priv); // throws error
```
To access the variable, a helper function would need to be created that returns the private variable.
```js
function func() {
  var priv = "secret code";
  return function() {
    return priv;
  }
}
var getPriv = func();
console.log(getPriv()); // => secret code
```

### Q13: Explain the Prototype Design Pattern
The Prototype Pattern creates new objects, but rather than creating non-initialized objects it returns objects that are initialized with values it copied from a prototype - or sample - object. The Prototype pattern is also referred to as the Properties pattern.

An example of where the Prototype pattern is useful is the initialization of business objects with values that match the default values in the database. The prototype object holds the default values that are copied over into a newly created business object.

Classical languages rarely use the Prototype pattern, but JavaScript being a prototypal language uses this pattern in the construction of new objects and their prototypes.

### Q14: How would you add your own method to the Array object so the following code would work?
```js
var arr = [1, 2, 3, 4, 5];
var avg = arr.average();
console.log(avg);
```
JavaScript is not class based, but it is a prototype-based language. This means that each object is linked to another object, its prototype, and it inherits its methods. You can follow the prototype chain for each object up until you reach the null object which has no prototype. We need to add a method to the global Array object, and we will do this by modifying the Array prototype.
```js
Array.prototype.average = function() {
  // calculate sum
  var sum = this.reduce(function(prev, cur) { return prev + cur; });
  // return sum divided by number of elements
  return sum / this.length;
}

var arr = [1, 2, 3, 4, 5];
var avg = arr.average();
console.log(avg); // => 3
```

### Q15: What is Hoisting in JavaScript?
Hoisting is the JavaScript interpreter's action of moving all variable and function declarations to the top of the current scope. There are two types of hoisting:
* variable hoisting - rare
* function hoisting - more common

Wherever a var (or function declaration) appears inside a scope, that declaration is taken to belong to the entire scope and accessible everywhere throughout.
```
var a = 2;
foo();                 // works because `foo()`
                         // declaration is "hoisted"
function foo() {
    a = 3;
    console.log( a );   // 3
    var a;             // declaration is "hoisted"
                         // to the top of `foo()`
}
console.log( a );   // 2

### Q16: 
