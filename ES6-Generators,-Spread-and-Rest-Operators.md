# Iterator and Iterable

* Iterator is an object designed to pass through all elements of a collection (to enumerate a collection). In JS iterators are objects having function `next()`. `next()` returns an object holding value and done (Boolean)
```
function reverseArrayIterator(arr) {
    let index = arr.length - 1;
    return {
	next: function () {
	    if (index >= 0) {
		 return { value: arr[index--], done: false };
	    } else {
		return { done: true };
	    }
    }
}
```
```
let arr = [10, 20, 30];
let iterator = reverseArrayIterator(arr);
while (true) {
    let item = iterator.next();
    if (item.done) {
        break;
    }
    console.log(item.value);
}
for (let item of reverseArrayIterator(arr)) {
    console.log(item);
}
// TypeError: reverseArrayIterator(...)[Symbol.iterator] is not a function
```

* Iterable is an object that holds an iterator object under a key `Symbol.iterator`. Iterables can be enumerated in `for … of` loop.
```
function reverseArrayIterable(arr) {
    let index = arr.length-1;
    return {
        [Symbol.iterator]: function() { return this; },
        ['next']: function() {
            if (index >= 0) {
                return { value: arr[index--], done: false };
            } else {
                return { done: true };
            } 
   }
}
let arr = [10, 20, 30];
for (let x of reverseArrayIterable(arr))
console.log(x); // 30 20 10
```

# Generator Functions 

* Generator functions in JS produce a sequence of values
* Maintain internal state and yields values one by one
* Dramatically simplifies how we write iterables
* Each call produces a new value (until the sequence is finished)

When standard Javascript functions are invoked, they run until they return a value or reach the end of the function. At that point, they’re finished. ES6 introduces a new type of function called generators.

A generator is a special type of function that can be entered and exited a number of times. You might hear people describe it as, “a function that can be paused”.
Generators allow us to invoke a function thereby running a bit of code inside of that function and then exiting that function when we choose. Think of generators as giving us control over the flow of a function. When we want to re-enter that function, we can re-enter at the same place where we last exited.

```
function* oddNums() {
    let num = -1;
    while (true) {
        yield num += 2;
    }
}
let g = oddNums();

for (let i=0; i<10; i++) {
    console.log(g.next()); // {value: 1, done: false} {value: 3, done: false} ... in case while loop is ended
                           // { value: undefined, done: true }
}
```
```
function* reverseArrayGenerator(arr) {
    for (let i = arr.length-1; i>=0; i--) {
        yield arr[i];
    }
}
let arr = [10, 20, 30];

for (let x of reverseArrayGenerator(arr)) {
    console.log(x);
}
```

# Rest and Spread Operators 

### Rest 
```
function add(...numbersToAdd) {
  return numbersToAdd.reduce((sum, next) => sum + next);
}
 
add(1, 2, 3); // 6
```
This operator takes the form ...variableName as the last parameter to a function. It will assign to variableName all the remaining parameters after those that were already assigned.

### Spread

The spread operator has the same appearance as the Rest parameter operator (...variableName), but appears in a different place in the code.
```
function add(...numbersToAdd) { // This is a Rest parameter
  return numbersToAdd.reduce((sum, next) => sum + next);
}
 
var numbers = [1, 2, 3];
add(...numbers); // this is a Spread operator
// The above is functionally the same as:
add(1, 2, 3);
```
```
let arr = [10, 20, 30];
let newArr = [0, ...arr, 40, 50];
console.log(newArr); // [0, 10, 20, 30, 40, 50]
let values = [10, 5, 100, 30, -7];
console.log(Math.max(...values)); // 100
let dateInfo = [2016, 2, 27];
console.log(new Date(...dateInfo)); // Sun Mar 27 2016
```
**New Stuffs**
```js
// Rest properties for object destructuring assignment:
const person = {
    firstName: 'Sebastian',
    lastName: 'Markbåge',
    country: 'USA',
    state: 'CA',
};
const { firstName, lastName, ...rest } = person;
console.log(firstName); // Sebastian
console.log(lastName); // Markbåge
console.log(rest); // { country: 'USA', state: 'CA' }

// Spread properties for object literals:
const personCopy = { firstName, lastName, ...rest };
console.log(personCopy);
// { firstName: 'Sebastian', lastName: 'Markbåge', country: 'USA', state: 'CA' }
```
Spread properties offer a more elegant alternative to Object.assign() in many situations:
```js
// Shallow-clone an object:
const data = { x: 42, y: 27, label: 'Treasure' };
// The old way:
const clone1 = Object.assign({}, data);
// The new way:
const clone2 = { ...data };
// Either results in:
// { x: 42, y: 27, label: 'Treasure' }

// Merge two objects:
const defaultSettings = { logWarnings: false, logErrors: false };
const userSettings = { logErrors: true };
// The old way:
const settings1 = Object.assign({}, defaultSettings, userSettings);
// The new way:
const settings2 = { ...defaultSettings, ...userSettings };
// Either results in:
// { logWarnings: false, logErrors: true }
```
However, there are some subtle differences in how spreading handles setters:

1. `Object.assign()` triggers setters; spread doesn’t.
1. You can stop `Object.assign()` from creating own properties via inherited read-only properties, but not the spread operator.
