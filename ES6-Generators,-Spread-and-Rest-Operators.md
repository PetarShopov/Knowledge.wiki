# Iterator and Iterable

### Iterator 
An object designed to pass through all elements of a collection (to enumerate a collection). In JS iterators are objects having function `next()`. `next()` returns an object holding value and done (Boolean)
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

### Iterable 
An object that holds an iterator object under a key `Symbol.iterator`. Iterables can be enumerated in `for … of` loop.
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
```js
class SimpleIterable {
    constructor() {
        this.index = 0
        this.values = [3,1,4]
    }

    next() {
        const value = this.values[this.index]
        const done = !(this.index in this.values)
        this.index += 1
        return { value, done }
    }

    [Symbol.iterator]() {
        return {
            next: () => this.next()
        }
    }   
}

const iter = new SimpleIterable()
for (const value of iter) {
    console.log('value = ' + value)
}
// value = 3 value = 1 value = 4
```
### Asynchronous Iterators
Currently, JavaScript's iterators are synchronous, but asynchronous iterators are coming in ES2018. They are already implemented in recent versions of node, and we can play with them using the --harmony-async-iteration flag. Let's modify our existing example to use asynchronous iterators:
```js
const timer = () => setInterval(()=>console.log('tick'), 500)

class SimpleAsyncIterable {
    constructor() {
        this.index = 0
        this.values = [3,1,4]
    }

    next() {
        const value = this.values[this.index]
        const done = !(this.index in this.values)
        this.index += 1
        return new Promise(
            resolve=>setTimeout(()=>resolve({ value, done }), 1000))
    }

    [Symbol.asyncIterator]() {
        return {
            next: () => this.next()
        }
    }   
}

const main = async () => {
    const t = timer()

    const iter = new SimpleAsyncIterable()
    for await (const value of iter) {
        console.log('value = ' + value)
    }

    clearInterval(t)    
}

main()
```
What’s different?

* We can see that instead of just returning a `{value, done}` tuple, our `next` method now returns a promise that resolves into a `{value, done}` tuple.
* Also, we now implement a `Symbol.asyncIterator` function instead of `Symbol.iterator`.
* The syntax of `for...of` has been changed into an asynchronous form: `for await...of`.

Since we can only use `await` in a function that is marked `async`, I've moved the driving code into an `async` `main` function. I've also added a timer so that we can clearly see that the `for await...of` construct is non-blocking.
Let's see our asynchronous iterable in action:
```
C:\dev>node --harmony-async-iteration asyncIter.js
tick
value = 3
tick
tick
value = 1
tick
tick
value = 4
tick
tick
```
Great, it worked! We can see that for `await...of` uses `Symbol.asyncIterator` to await each promise. If the `done` flag is false, `for await...of` will then retrieve the value on each iteration of the loop. Once it hits an object with a `done` flag of true, the loop ends.

It is possible to achieve a similar effect using synchronous iterators by returning a promise for the `value` attribute. However, `done` would not be asynchronous in that case.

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

### Asynchronous Generators
Would it be possible to yield in an async function? In other words, can we combine an async function with a generator function?

To explore this question, let’s start with a normal synchronous generator function:
```js
const random = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min

const getValue = () => {
    return random(1,10)
}

const numberGenerator = function* () {
    for (let i=0; i<5; i++) {
        const value = getValue() 
        yield value**2
    }
}

const main = () => {
    const numbers = numberGenerator()
    for (const v of numbers) {
        console.log('number = ' + v)
    }
}

main()
// C:\dev\gen.js:12
// number = 1 number = 64 number = 36 number = 25 number = 49
```
My idea was to change `getValue` to return a promise and to modify `numberGenerator` to `await` this promise, then `yield` a value. I tried something like the following:
```js
const random = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min

const getValue = () => {
    //return promise instead of value
    return new Promise(resolve=>{
        setTimeout(()=>resolve(random(1,10)), 1000)
    })
}

const numberGenerator = function* () {
    for (let i=0; i<5; i++) {
        const value = await getValue() //await promise
        yield value**2
    }
}

const main = () => {
    const numbers = numberGenerator()
    for (const v of numbers) {
        console.log('number = ' + v)
    }
}

main()
// C:\dev\gen.js:12
// const value = await getValue() //await promise
//                            ^^^^^
// SyntaxError: await is only valid in async function
//  at new Script (vm.js:51:7)
```
Okay, that makes sense: We need to make our numberGenerator function async. Let's try that!
```js
const numberGenerator = async function* () { //added async
```
Does it work?
```
// C:\dev\gen.js:12
const numberGenerator = async function* () { //added async
                                      ^
SyntaxError: Unexpected token *
    at new Script (vm.js:51:7)
```
Ouch, it didn't work. This is what led me to do some online searching on the topic. It turns out this kind of functionality is going to be released in ES2018, and we can use it already in a recent version of node with the --harmony-async-iteration flag.

Let's see this in action:
```js
const timer = () => setInterval(()=>console.log('tick'), 1000)

const random = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min

const getValue = () => {
    //return promise instead of value
    return new Promise(resolve=>{
        setTimeout(()=>resolve(random(1,10)), 1000)
    })
}

const numberGenerator = async function* () { //added async
    for (let i=0; i<5; i++) {
        const value = await getValue() //await promise
        yield value**2
    }
}

//main is 'async'
const main = async () => {
    const t = timer()
    const numbers = numberGenerator()

    //use 'for await...of' instead of 'for...of'
    for await (const v of numbers) {
        console.log('number = ' + v)
    }

    clearInterval(t)
}

main()
```
There are a few small changes from the previous version of the code:

* The main function's `for...of loop` becomes a `for await...of loop`.
* Since we are using `await`, main has to be marked as `async`

A timer was also added so we can confirm that the generator is indeed asynchronous.

Let's take a look at the results:
```js
C:\dev>node --harmony-async-iteration gen.js
tick
number = 16
tick
number = 1
tick
number = 100
tick
number = 100
tick
number = 49
```
It worked!

The yield in an async generator function is similar to the yield in a normal (synchronous) generator function. The difference is that in the regular version, yield produces a {value, done} tuple, whereas the asynchronous version produces a promise that resolves to a {value, done} tuple.

### Pipelining Asynchronous Generators Together

Let's look at a neat little application of this technology: We will create an asynchronous generator function that drives another one. The resulting pipeline can allow one to perform arbitrary transformations on asynchronous data streams.

First we'll write an asynchronous generator that produces an endless stream of values. Every second it generates a random value between 0 and 100:
```js
const random = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min

const asyncNumberGenerator = async function* () {
    while (true) {
        const randomValue = random(0,100)

        const p = new Promise(resolve=>{
            setTimeout(()=>resolve(randomValue), 1000)
        })      

        yield p
    }
}
```
Now we'll write a function, `createStatsReducer`. This function returns a callback function, `exponentialStatsReducer`, that will be used to iteratively calculate the exponential moving average on this stream of data:
```js
const createStatsReducer = alpha => { 
    const beta = 1 - alpha

    const exponentialStatsReducer = (newValue, accumulator) => {
        const redistributedMean = beta * accumulator.mean

        const meanIncrement = alpha * newValue

        const newMean = redistributedMean + meanIncrement

        const varianceIncrement = alpha * (newValue - accumulator.mean)**2

        const newVariance = beta * (accumulator.variance + varianceIncrement)

        return {
            lastValue: newValue,
            mean: newMean,
            variance: newVariance
        }
    }

    return exponentialStatsReducer
}
```
Next up we have a second asynchronous generator function, asyncReduce. This one applies a reducer to an asynchronous iterable. It works like JavaScript's built-in Array.prototype.reduce. However, the standard version goes through an entire array to produce a final value, whereas our version applies the reduction lazily. This allows us to use an infinite sequence of values (our asynchronous number generator above) as the data source:
```js
const asyncReduce = async function* (iterable, reducer, accumulator) {
    for await (const item of iterable) {
        const reductionResult = reducer(item, accumulator)

        accumulator = reductionResult

        yield reductionResult
    }
}
```
Let's tie this all together. The code below will pipe an endless sequence of asynchronously-generated numbers into our asynchronous reduce. We will loop through the resulting values (forever), obtaining the updated mean, variance, and standard deviation as new values arrive:
```js
const timer = () => setInterval(()=>console.log('tick'), 1000)

const main = async () => {
    const t = timer()

    const numbers = asyncNumberGenerator()

    const firstValue = await numbers.next()

    //initialize the mean to the first value
    const initialValue = { mean: firstValue.value, variance: 0 }

    console.log('first value = ' + firstValue.value)

    const statsReducer = createStatsReducer(0.1)

    const reducedValues = asyncReduce(numbers, statsReducer, initialValue)

    for await (const v of reducedValues) {
        const lastValue = v.lastValue
        const mean = v.mean.toFixed(2)
        const variance = v.variance.toFixed(2)
        const stdev = Math.sqrt(v.variance).toFixed(2)

        console.log(`last value = ${lastValue}, stats = { mean: ${mean}`
            + `, variance: ${variance}, stdev: ${stdev} }`)
    }

    clearInterval(t)
}

main()
```
Let's take a look at some sample output:
```js
C:\dev>node --harmony-async-iteration async_stats.js
tick
first value = 51
tick
last value = 97, stats = { mean: 55.60, variance: 190.44, stdev: 13.80 }
tick
last value = 73, stats = { mean: 57.34, variance: 198.64, stdev: 14.09 }
tick
last value = 11, stats = { mean: 52.71, variance: 372.05, stdev: 19.29 }
tick
last value = 42, stats = { mean: 51.64, variance: 345.16, stdev: 18.58 }
tick
last value = 42, stats = { mean: 50.67, variance: 319.00, stdev: 17.86 }
tick
last value = 60, stats = { mean: 51.60, variance: 294.93, stdev: 17.17 }
^C
```
We now get continually updating statistics on our asynchronous stream of values. Neat!

I think that asynchronous generator functions will be especially useful to do processing on sources of asynchronous data along these lines.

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
