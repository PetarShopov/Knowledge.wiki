## ECMAScript 2016

### 1. Array.prototype.includes

`includes` is a simple instance method on the Array and helps to easily find if an item is in the Array (including `NaN` unlike `indexOf`).
```js
const arr = [1, 2, 3, 4, NaN];

//instead of
if(arr.indexOf(3) >= 0) {
    console.log(true);
}
//use
if(arr.includes(3)){
    console.log(true);
}
//PS: Note that indexOf doesn't work for searching NaN
arr.includes(NaN); //true
arr.indexOf(NaN); //-1
```

### 2. Exponentiation infix operator

Math operations like addition and subtraction have infix operators like `+` and `-` , respectively. Similar to them, the `**` infix operator is commonly used for exponent operation. In ECMAScript 2016, the `**` was introduced instead of `Math.pow` .
```js
//instead of
Math.pow(7,2) //49
//use
7**2 //49
```

## ECMAScript 2017

### 1. Object.values()

`Object.values()` is a new function that’s similar to `Object.keys()` but returns all the values of the Object’s own properties excluding any value(s) in the prototypical chain.
```js
const cars = {BMW: 3, Tesla: 2, Toyota: 1};
//ES2015
const vals = Object.keys(cars).map(key => cars[key]);
console.log(vals); //[3, 2, 1];
//ES2017
const vals = Object.values(cars);
console.log(vals); //[3, 2, 1];
```

### 2. Object.entries()

`Object.entries()` is related to `Object.keys` , but instead of returning just keys, it returns both keys and values in the array fashion. This makes it very simple to do things like using objects in loops or converting objects into Maps.

Example 1:
```js
const cars = {BMW: 3, Tesla: 2, Toyota: 1};
//ES5.1
//instead of extracting keys and then again looping
Object.keys(cars).forEach(key => console.log('key: ' + key + 'value: ' + cars[key]));
//ES2017 (ES8)
for (let [key, value] of Object.entries(cars)){
    console.log(`key: ${key} value: ${value}`);
}
```
Example 2:
```js
const cars = {BMW: 3, Tesla: 2, Toyota: 1};
//ES2015
//instead of get object keys and then add each item to Map in the loop
const map1 = new Map();
Object.keys(cars).forEach(key => map1.set(key, cars[key]));
console.log(map1); // Map { `BMW` => 3, `Tesla` => 2, `Toyota` => 1}
//ES2017 (ES8)
const map = new Map(Object.entries(cars));
console.log(map); // Map { `BMW` => 3, `Tesla` => 2, `Toyota` => 1}
```

### 3. String padding

Two instance methods were added to String — `String.prototype.padStart` and `String.prototype.padEnd` — that allow appending/prepending either an empty string or some other string to the start or the end of the original string.
```js
'someString'.padStart(numberOfCharcters, stringForPadding); 
'5'.padStart(10) // '          5'
'5'.padStart(10, '=*') //'=*=*=*=*=5'
'5'.padEnd(10) // '5         '
'5'.padEnd(10, '=*') //'5=*=*=*=*='
```
#### 3.1 padEnd example:
`padEnd` really comes in handy when we are printing multiple items of varying lengths and want to right-align them properly.

The example below is a good realistic example of how `padEnd` , `padStart` , and `Object.entries` all come together to produce a beautiful output.
```js
const cars = {
  '🚙BMW': '10',
  '🚘Tesla': '5',
  '🚖Lamborghini': '0'
}
Object.entries(cars).map(([name, count]) => {
  //padEnd appends ' -' until the name becomes 20 characters
  //padStart prepends '0' until the count becomes 3 characters.
  console.log(`${name.padEnd(20, ' -')} Count: ${count.padStart(3, '0')}`)
});
//Prints..
// 🚙BMW - - - - - - -  Count: 010
// 🚘Tesla - - - - - -  Count: 005
// 🚖Lamborghini - - -  Count: 000
```
#### 3.2 ⚠️ padStart and padEnd on Emojis and other double-byte chars
Emojis and other double-byte chars are represented using multiple bytes of unicode. So padStart and padEnd might not work as expected!⚠️

For example: Let’s say we are trying to pad the string `heart` to reach `10` characters with the ❤️ emoji. The result will look like below:
```js
//Notice that instead of 5 hearts, there are only 2 hearts and 1 heart that looks odd!
'heart'.padStart(10, "❤️"); // prints.. '❤️❤️❤heart'
```
This is because ❤️ is 2 code points long (`'\u2764\uFE0F'`)! The word `heart` itself is 5 characters, so we only have a total of 5 chars left to pad. So what happens is that JS pads two hearts using `'\u2764\uFE0F'` and that produces ❤️❤️. For the last one it simply uses the first byte of the heart `\u2764` which produces ❤

So we end up with: `❤️❤️❤heart`

### 4. Object.getOwnPropertyDescriptors

This method returns all the details (including getter getand setter set methods) for all the properties of a given object. The main motivation to add this is to allow shallow copying / cloning an object into another object that also copies getter and setter functions as opposed to Object.assign .

Object.assign shallow copies all the details except getter and setter functions of the original source object.

The example below shows the difference between `Object.assign` and `Object.getOwnPropertyDescriptors` along with `Object.defineProperties` to copy an original object `Car` into a new object `ElectricCar` . You’ll see that by using `Object.getOwnPropertyDescriptors` ,`discount` getter and setter functions are also copied into the target object.
```js
var Car = {
 name: 'BMW',
 price: 1000000,
 set discount(x) {
  this.d = x;
 },
 get discount() {
  return this.d;
 },
};
//Print details of Car object's 'discount' property
console.log(Object.getOwnPropertyDescriptor(Car, 'discount'));
//prints..
// { 
//   get: [Function: get],
//   set: [Function: set],
//   enumerable: true,
//   configurable: true
// }
//Copy Car's properties to ElectricCar using Object.assign
const ElectricCar = Object.assign({}, Car);
//Print details of ElectricCar object's 'discount' property
console.log(Object.getOwnPropertyDescriptor(ElectricCar, 'discount'));
//prints..
// { 
//   value: undefined,
//   writable: true,
//   enumerable: true,
//   configurable: true 
  
// }
//⚠️Notice that getters and setters are missing in ElectricCar object for 'discount' property !👎👎
//Copy Car's properties to ElectricCar2 using Object.defineProperties 
//and extract Car's properties using Object.getOwnPropertyDescriptors
const ElectricCar2 = Object.defineProperties({}, Object.getOwnPropertyDescriptors(Car));
//Print details of ElectricCar2 object's 'discount' property
console.log(Object.getOwnPropertyDescriptor(ElectricCar2, 'discount'));
//prints..
// { get: [Function: get],  👈🏼👈🏼👈🏼
//   set: [Function: set],  👈🏼👈🏼👈🏼
//   enumerable: true,
//   configurable: true 
// }
// Notice that getters and setters are present in the ElectricCar2 object for 'discount' property!
```

### 5. Add trailing commas in the function parameters

This is a minor update that allows us to have trailing commas after the last function parameter. Why? To help with tools like git blame to ensure only new developers get blamed.

The below example shows the problem and the solution.
```js
//ES5
function Person(
    name,
    age
){
this.name = name;
this.age = age;
} 
//ECMAScript 2017
function Person(
    name,
    age, // can add comma here, prevents a lot of issues
){
this.name = name;
this.age = age;
} 
```
Note: You can also call functions with trailing commas!

### 6. Async/Await

This, by far, is the most important and most useful feature if you ask me. Async functions allows us to not deal with callback hell and make the entire code look simple.

The `async` keyword tells the JavaScript compiler to treat the function differently. The compiler pauses whenever it reaches the `await` keyword within that function. It assumes that the expression after `await` returns a promise and waits until the promise is resolved or rejected before moving further.

In the example below, the getAmount function is calling two asynchronous functions `getUser` and `getBankBalance` . We can do this in promise, but using `async await` is more elegant and simple.
```js
//Instead of 
//ES2015 Promise
function getAmount(userId) {
    getUser(userId)
        .then(getBankBankBalance)
        .then(amount => {
            console.log(amount);
        });
}

//Use..
//ES2017
async function getAmount2(userId) {
    var user = await getUser(userId);
    var amount = await getBankBalance(user);
    console.log(amount)
}

getAmount('1') // $1,000
getAmount2('1') // $1,000

function getUser(userId){
    return new Promise(resolve => {
        setTimeout(() => {
            resolve('john');
        }, 1000);
    })
}

function getBankBalance(userId){
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (user === 'john') {
                resolve('$1,000')
            } else {
                reject('unknown user');
            }
        }, 1000);
    });
}
```

#### 6.1 Async functions themselves return a Promise.

If you are waiting for the result from an async function, you need to use Promise’s `then` syntax to capture its result.

In the following example, we want to log the result using `console.log` but not within the doubleAndAdd. So we want to wait and use `then` syntax to pass the result to `console.log`.
```js
//Async functions themselves return a Promise!
async function doubleAndAdd(a, b) {
    a = await doubleAfter1Sec(a);
    b = await doubleAfter1Sec(b);
    return a+ b;
}

//Usage:
doubleAndAdd(1, 2).then(console.log);

function doubleAfter1Sec(param) {
    return new Promise (resolve => {
        setTimeout(resolve(param * 2), 1000);
    });
}
```

#### 6.2 Calling async/await in parallel
In the previous example we are calling await twice, but each time we are waiting for one second (total 2 seconds). Instead we can parallelize it since `a` and `b` are not dependent on each other using `Promise.all`.
```js
//Async functions themselves return a Promise!
async function doubleAndAdd(a, b) {
    //Notice that i'm using Promise.all and the use of Array destructuring 
    [a, b] = await Promise.all([doubleAfter1Sec(a), doubleAfter1Sec(b)]);
    return a+ b;
}

//Usage:
doubleAndAdd(1, 2).then(console.log);

function doubleAfter1Sec(param) {
    return new Promise (resolve => {
        setTimeout(resolve(param * 2), 1000);
    });
}
```
#### 6.3 Error handling async/await functions
There are various ways to handle errors when using async await.

##### Option 1 — Use try catch within the function
```js
//Option 1 - Use try catch within the function
async function doubleAndAdd(a, b) {
 try {
  a = await doubleAfter1Sec(a);
  b = await doubleAfter1Sec(b);
 } catch (e) {
  return NaN; //return something
 }
return a + b;
}
//Usage:
doubleAndAdd('one', 2).then(console.log); // NaN
doubleAndAdd(1, 2).then(console.log); // 6
function doubleAfter1Sec(param) {
 return new Promise((resolve, reject) => {
  setTimeout(function() {
   let val = param * 2;
   isNaN(val) ? reject(NaN) : resolve(val);
  }, 1000);
 });
}
```
##### Option 2— Catch every await expression
Since every await expression returns a Promise, you can catch errors on each line as shown below.
```js
//Option 2 - *Catch* errors on  every await line
//as each await expression is a Promise in itself
async function doubleAndAdd(a, b) {
 a = await doubleAfter1Sec(a).catch(e => console.log('"a" is NaN')); // 👈
 b = await doubleAfter1Sec(b).catch(e => console.log('"b" is NaN')); // 👈
 if (!a || !b) {
  return NaN;
 }
 return a + b;
}
//Usage:
doubleAndAdd('one', 2).then(console.log); // NaN  and logs:  "a" is NaN
doubleAndAdd(1, 2).then(console.log); // 6
function doubleAfter1Sec(param) {
 return new Promise((resolve, reject) => {
  setTimeout(function() {
   let val = param * 2;
   isNaN(val) ? reject(NaN) : resolve(val);
  }, 1000);
 });
}
```
##### Option 3 — Catch the entire async-await function
```js
//Option 3 - Dont do anything but handle outside the function
//since async / await returns a promise, we can catch the whole function's error
async function doubleAndAdd(a, b) {
 a = await doubleAfter1Sec(a);
 b = await doubleAfter1Sec(b);
 return a + b;
}
//Usage:
doubleAndAdd('one', 2)
.then(console.log)
.catch(console.log); // 👈👈🏼<------- use "catch"
function doubleAfter1Sec(param) {
 return new Promise((resolve, reject) => {
  setTimeout(function() {
   let val = param * 2;
   isNaN(val) ? reject(NaN) : resolve(val);
  }, 1000);
 });
}
```

## ECMAScript 2018

### 1. Shared memory and atomics

This is a huge, pretty advanced feature and is a core enhancement to JS engines.

**The main idea is to bring some sort of multi-threading feature to JavaScript so that JS developers can write high-performance, concurrent programs in the future by allowing to manage memory by themselves instead of letting JS engine manage memory.**

This is done by a new type of a global object called **SharedArrayBuffer** that essentially stores data in a **shared memory space**. So this data can be shared between the main JS thread and web-worker threads.

Until now, if we want to share data between the main JS thread and web-workers, we had to copy the data and send it to the other thread using `postMessage` . Not anymore!

You simply use SharedArrayBuffer and the data is instantly accessible by both the main thread and multiple web-worker threads.

But sharing memory between threads can cause race conditions. To help avoid race conditions, the “Atomics” global object is introduced. Atomics provides various methods to lock the shared memory when a thread is using its data. It also provides methods to update such data in that shared memory safely.

The recommendation is to use this feature via some library, but right now there are no libraries built on top of this feature.

This ECMAScript proposal joined the ES2017 line up and introduces `SharedArrayBuffer` and a namespace object `Atomics` with helper functions. Super high-level (pun intended), this proposal is our next step towards high-level parallelism in JavaScript.

We're using JavaScript for more and more operations in the browser relying on Just-in-Time compilers and fast CPUs. Unfortunately, as Lars T. Hansen says in his awesome post, A Taste of JavaScript's New Parallel Primitives from May 2016:

But JS JITs are now improving more slowly, and CPU performance improvement has mostly stalled. Instead of faster CPUs, all consumer devices — from desktop systems to smartphones — now have multiple CPUs (really CPU cores), and except at the low end they usually have more than two. A programmer who wants better performance for her program has to start using multiple cores in parallel. That is not a problem for "native" applications, which are all written in multi-threaded programming languages (Java, Swift, C#, and C++), but it is a problem for JS, which has very limited facilities for running on multiple CPUs (web workers, slow message passing, and few ways to avoid data copying).

#### SharedArrayBuffer

This proposal provides us with the building blocks for multi-core computation to research different approaches to implement higher-level parallel constructs in JavaScript. What might those building blocks be? May I introduce you to `SharedArrayBuffer`. MDN has a great succinct definition so I'll just plop that in right here:

The `SharedArrayBuffer` object is used to represent a generic, fixed-length raw binary data buffer, similar to the `ArrayBuffer` object, but in a way that they can be used to create views on shared memory. Unlike an `ArrayBuffer`, a `SharedArrayBuffer` cannot become detached.

Basically, one of the first ways we were able to run tasks in parallel was with web workers. Since the workers ran in their own global environments they were unable to share, by default, until communication between the workers, or between workers and the main thread, evolved. The `SharedArrayBuffer` object allows you to share bytes of data between multiple workers and the main thread. Plus, unlike its predecessor `ArrayBuffer`, the memory represented by `SharedArrayBuffer` can be referenced from multiple agents (i.e. web workers or the web page's main program) simultaneously. You can do this using postMessage to transfer the `SharedArrayBuffer` from one of these agents to the another. Put it all together, and what do you got? Transferring data between multiple workers and the main thread using `SharedArrayBuffer` so that you can execute multiple tasks at once which == parallelism in JavaScript. But wait, there's more!

#### SharedArrayBuffer Update

Before we move on it's important to note some current hold-ups for `SharedArrayBuffer`. If you've been paying attention to the news lately you may be aware of the processor chip security design flaw causing two vulnerabilities: `Meltdown` and `Spectre`. Feel free to read up on it but just know that browsers are disabling `SharedArrayBuffer` until this issue is resolved.

SharedArrayBuffer is being disabled because you can update its values in a worker, in a tight loop. Then, from another thread, that data can be used as a high-resolution timer.

It'll return once the underlying processor issues are patched.


#### Atomics

Okay, the next stop on this parallel train: `Atomics`, which is a global variable that has two methods. First, let me present you with the problem the `Atomics` methods solve. When sharing a `SharedArrayBuffer` between agents (as a reminder agents are the web workers or the web page's main program) each of those agents can read and write to its memory at any time. So, how do you keep this sane and organized, making sure each agent knows to wait for another agent to finish writing their data?

`Atomics` methods wake and load! Agents will "sleep" in the wait queue while waiting for another agent to finish writing their data, so `Atomics.wake` is a method that lets them know to wake up. When you need to read the data you use `Atomics.load` to load data from a certain location. The location is based on the methods two parameters: a `TypedArray`, an array-like mechanism for accessing raw binary data (what `SharedArrayBuffer` is using), and an index to find the position in that `TypedArray`. There is more to it than what we've just covered but that's the gist of it.

For now, `Atomics` has only these two methods. Eventually, Hansen (our lovely author of this proposal and explainer of parallel things) says, there should be more methods, like `store` and `compareExchange`, to truly implement synchronization. Again, we are at the beginning stages of parallelism in JavaScript and this proposal is providing us with the building blocks to get there.

### 2. Asynchronous Iteration

This is an *extremely* useful feature. Basically it allows us to create loops of async code with ease!

This feature adds a new `for-await-of` loop that allows us to call async functions that return promises (or Arrays with a bunch of promises) in a loop. The cool thing is that the loop waits for each Promise to resolve before doing to the next loop.
```js
const promises = [
    new Promise(resolve => resolve(1)),
    new Promise(resolve => resolve(2)),
    new Promise(resolve => resolve(3)),
];
//Before: for-of uses regular sync iterator, doesn't wait for promises to resolve 
async function test1() {
    for (const obj of promises) {
        console.log(obj); // Logs 3 promise objects
    }
}
//After: for-await-of uses Asyn sync iterator, waits for promises to resolve for each loop
async function test2() {
    for await (const obj of promises) {
        console.log(obj); // Logs 1, 2, 3
    }
}
test1(); // promise, promise, promise
test2(); // logs 1, 2, 3
```

### 3. Promise.finally()

A Promise chain can either succeed and reach the final `.then()` or fail and trigger a `.catch()` block. In some cases, you want to run the same code regardless of the outcome — for example, to clean up, remove a dialog, close a database connection etc.

The `.finally()` prototype allows you to specify final logic in one place rather than duplicating it within the last `.then()` and `.catch()`:
```js
function doSomething() {
  doSomething1()
  .then(doSomething2)
  .then(doSomething3)
  .catch(err => {
    console.log(err);
  })
  .finally(() => {
    // finish here!
  });
}
```

### 4. Rest/Spread Properties

ES2015 introduced the rest parameters and spread operators. The three-dot (`...`) notation applied to array operations only. Rest parameters convert the last arguments passed to a function into an array:
```js
restParam(1, 2, 3, 4, 5);

function restParam(p1, p2, ...p3) {
  // p1 = 1
  // p2 = 2
  // p3 = [3, 4, 5]
}
```

The spread operator works in the opposite way, and turns an array into separate arguments which can be passed to a function. For example, `Math.max()` returns the highest value, given any number of arguments:
```js
const values = [99, 100, -1, 48, 16];
console.log( Math.max(...values) ); // 100
```
ES2018 enables similar rest/spread functionality for object destructuring as well as arrays. A basic example:
```js
const myObject = {
  a: 1,
  b: 2,
  c: 3
};

const { a, ...x } = myObject;
// a = 1
// x = { b: 2, c: 3 }
```
Or you can use it to pass values to a function:
```js
restParam({
  a: 1,
  b: 2,
  c: 3
});

function restParam({ a, ...x }) {
  // a = 1
  // x = { b: 2, c: 3 }
}
```
Like arrays, you can only use a single rest parameter at the end of the declaration. In addition, it only works on the top level of each object and not sub-objects.

The spread operator can be used within other objects. For example:
```js
const obj1 = { a: 1, b: 2, c: 3 };
const obj2 = { ...obj1, z: 26 };
// obj2 is { a: 1, b: 2, c: 3, z: 26 }
```
You could use the spread operator to clone objects (`obj2 = { ...obj1 };`), but be aware you only get shallow copies. If a property holds another object, the clone will refer to the same object.

### 5. Regular Expression Named Capture Groups

JavaScript regular expressions can return a match object — an array-like value containing matched strings. For example, to parse a date in YYYY-MM-DD format:
```js
const
  reDate = /([0-9]{4})-([0-9]{2})-([0-9]{2})/,
  match  = reDate.exec('2018-04-30'),
  year   = match[1], // 2018
  month  = match[2], // 04
  day    = match[3]; // 30
```
It’s difficult to read, and changing the regular expression is also likely to change the match object indexes.

ES2018 permits groups to be named using the notation ?<name> immediately after the opening capture bracket (. For example:
```js
const
  reDate = /(?<year>[0-9]{4})-(?<month>[0-9]{2})-(?<day>[0-9]{2})/,
  match  = reDate.exec('2018-04-30'),
  year   = match.groups.year,  // 2018
  month  = match.groups.month, // 04
  day    = match.groups.day;   // 30
```
Any named group that fails to match has its property set to undefined.

Named captures can also be used in replace() methods. For example, convert a date to US MM-DD-YYYY format:
```js
const
  reDate = /(?<year>[0-9]{4})-(?<month>[0-9]{2})-(?<day>[0-9]{2})/,
  d      = '2018-04-30',
  usDate = d.replace(reDate, '$<month>-$<day>-$<year>');
```

### 6. Regular Expression lookbehind Assertions

JavaScript currently supports lookahead assertions inside a regular expression. This means a match must occur but nothing is captured, and the assertion isn’t included in the overall matched string. For example, to capture the currency symbol from any price:
```js
const
  reLookahead = /\D(?=\d+)/,
  match       = reLookahead.exec('$123.89');

console.log( match[0] ); // $
```
ES2018 introduces lookbehind assertions that work in the same way, but for preceding matches. We can therefore capture the price number and ignore the currency character:
```js
const
  reLookbehind = /(?<=\D)\d+/,
  match        = reLookbehind.exec('$123.89');

console.log( match[0] ); // 123.89
```
This is a positive lookbehind assertion; a non-digit \D must exist. There’s also a negative lookbehind assertion, which sets that a value must not exist. For example:
```js
const
  reLookbehindNeg = /(?<!\D)\d+/,
  match           = reLookbehind.exec('$123.89');

console.log( match[0] ); // null
```

### 7. Regular Expression s (dotAll) Flag

A regular expression dot . matches any single character except carriage returns. The s flag changes this behavior so line terminators are permitted. For example:
```js
/hello.world/s.test('hello\nworld'); // true
```

### 8. Regular Expression Unicode Property Escapes

Until now, it hasn’t been possible to access Unicode character properties natively in regular expressions. ES2018 adds Unicode property escapes — in the form \p{...} and \P{...} — in regular expressions that have the u (unicode) flag set. For example:
```js
const reGreekSymbol = /\p{Script=Greek}/u;
reGreekSymbol.test('π'); // true
```

### 9.Template Literals Tweak

Finally, all syntactic restrictions related to escape sequences in template literals have been removed.

Previously, a \u started a unicode escape, an \x started a hex escape, and \ followed by a digit started an octal escape. This made it impossible to create certain strings such as a Windows file path C:\uuu\xxx\111.