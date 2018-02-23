Asynchronous programming deals with the needs to run several tasks (pieces of code) in parallel, in the same time. 
In JS the asynchronous programming is based on callbacks. You run a background task and pass a callback function.

## What are Promises

A promise is an object, holding an asynchronous operation, that may produce a single value some time in the future: either a resolved value, or a reason that it’s not resolved (e.g., a network error occurred). A promise may be in one of 3 possible states: fulfilled, rejected, or pending. Promise users can attach callbacks to handle the fulfilled value or the reason for rejection.

Promises are eager, meaning that a promise will start doing whatever task you give it as soon as the promise constructor is invoked. If you need lazy, check out observables or tasks.

Promises, have been around quite a while and are defined by a spec called Promise/A+. ES6 has adopted this spec for its Promise implementation; but there are other Promise libraries out there such as Q, Bluebird, RSVP and others that adhere to this spec and offer other features on top of it.

Promises give us a way to handle asynchronous processing in a more synchronous fashion. They represent a value that we can handle at some point in the future. And, better than callbacks here, Promises give us guarantees about that future value, specifically:

* No other registered handlers of that value can change it (the Promise is immutable)
* We are guaranteed to receive the value, regardless of when we register a handler for it, even if it's already resolved (in contrast to events, which can incur race conditions).

For example:
```
// an immediately resolved promise
var p2 = Promise.resolve("foo"); 

// can get it after the fact, unlike events
p2.then((res) => console.log(res)); 

var p = new Promise(function(resolve, reject) {  
   setTimeout(() => resolve(4), 2000);
});

// handler can't change promise, just value
p.then((res) => {  
  res += 2;  
  console.log(res);
});

// still gets 4
p.then((res) => console.log(res));  
```
But more than just allowing us to handle future values, they give us a much better way to control asynchronous program flow than plain callbacks. Plain callbacks don't really let us use our usual language features like return and throw to handle value and error processing in synchronous flows.

Let's get into the details...

## Creating Promises

The standard way to create a Promise is by using the `new Promise` constructor which accepts a handler that is given two functions as parameters. The first handler (typically named `resolve`) is a function to call with the future value when it's ready; and the second handler (typically named `reject`) is a function to call to reject the Promise if it can't resolve the future value.
```
var p = new Promise(function(resolve, reject) {  
   if (/* condition */) {
      resolve(/* value */);  // fulfilled successfully
   }
   else {
      reject(/* reason */);  // error, rejected
   }
});
```
In this way, a Promise itself has one of the following three states:

1. `Pending` - until a Promise is fulfilled it is in pending state
2. `Fulfilled` - when the first handler is called the Promise is considered fulfilled with the value passed to that handler.
3. `Rejected` - if the second handler is called, the Promise is considered rejected with the value passed to that handler.

A Promise can only be "settled" (meaning it has been fulfilled or rejected) once. Other consumers, as we stated previously, can not change the settled value.

You can also create an immediately resolved Promise by using the `Promise.resolve()` method.
```
var p = Promise.resolve(42);  
```

## Consuming Promises

Once we have a Promise, it can be passed around as a value. The Promise is a stand-in for a future value; and so it can be returned from a function, passed as a parameter and used in any other way a standard value would be used.

To consume the Promise - meaning we want to process the Promises value once fulfilled - we attach a handler to the Promise using it's .then() method. This method takes a function that will be passed the resolved value of the Promise once it is fulfilled.
```
var p = new Promise((resolve, reject) => resolve(5));  
p.then((val) => console.log(val)); // 5  
```
A Promise's `.then()` method actually takes two possible parameters. The first is the function to be called when the Promise is fulfilled and the second is a function to be called if the Promise is rejected.
```
p.then((val) => console.log("fulfilled:", val),  
       (err) => console.log("rejected: ", err));
```
You can omit either handler in a `.then()`, so sending a `null` as the first handler and providing the second is the same as the standard `Promise.catch()`, which takes a single handler to be called when a promise is rejected.

The following are equivalent:
```
p.then((val) => console.log("fulfilled:", val))  
 .catch((err) => console.log("rejected:", err));

p.then((val) => console.log("fulfilled:", val))  
 .then(null, (err) => console.log("rejected:", err));
```
And, as shown above `.then()` calls can be chained. If a handler returns a value in the a `.then()` call it is automatically wrapped in a Promise when returned and then properly unwrapped to pass the value to further chained `.then()` calls.

## Dealing with Errors

You should use `.catch()` for handling errors, rather than `.then(null, fn)`. Using `.catch()` is more explicit and idiomatic; and when chaining you can have a single `.catch()` at the end of the chain to handle any rejection or thrown exceptions from either the original promise or any of it's handlers.

Throwing an exception in a Promise will automatically reject that Promise as well. This is the same for `.then()` handlers and their results and return values as well - a thrown error is wrapped in a Promise and treated as a rejection. For example:
```
// A Promise that throws, rather than explicitly reject
var p1 = new Promise((resolve, reject) => {  
  if (true)  
    throw new Error("rejected!"); // same as rejection
  else
    resolve(4);
});

// trailing .catch() handles rejection
p1.then((val) => val + 2)  
 .then((val) => console.log("got", val))
 .catch((err) => console.log("error: ", err.message));
// => error: rejected!

// A fulfilled promise
var p2 = new Promise((resolve, reject) => {  
  resolve(4);
});

// Second .then throws error, .catch() still handles it
// as rejection anywhere in the processing chain of promise
p2.then((val) => val + 2)  
 .then((val) => { throw new Error("step 2 failed!") }) 
 .then((val) => console.log("got", val))
 .catch((err) => console.log("error: ", err.message));
// => error: step 2 failed!
```
Note that the exception thrown in the second block above (on Promise `p2's` chain), within the handler, does not reject the original promise. So if we had setup another process flow on that same promise, it would continue to work as long as no handler in its chain threw an exception.
```
// Second chain attached to fulfilled Promise
p2.then((val) => val + 4)  
 .then((val) => console.log("got:", val))
 .catch((err) => console.log("error:", err.message));

// => got: 8
```

## Composing Promises

Sometimes we're working with multiple Promises and we need to be able to start our processing when all of them are fulfilled. This is where `Promise.all()` comes in. `Promise.all()` takes an array of Promises and once all of them are fulfilled it fulfills its returned Promise with an array of their fulfilled values.

For example, let's say we have a function wrapper around jQuery's `.getJSON()` method to fetch JSON results from a url which returns a Promise.
```
var fetchJSON = function(url) {  
  return new Promise((resolve, reject) => {
    $.getJSON(url)
      .done((json) => resolve(json))
      .fail((xhr, status, err) => reject(status + err.message));
  });
}
```
Now we can setup an array of promises which will fulfill with the JSON results of fetching the response from each of the urls in our `itemUrls` array. `Promise.all()` will not fulfill until all the Promises in the array have fulfilled. If any of those promises are rejected (or throw an exception) then the `Promise.all()` Promise will reject and the `.catch()` below will be triggered.
```
var itemUrls = {  
    'http://www.api.com/items/1234',
    'http://www.api.com/items/4567'
  },
  itemPromises = itemUrls.map(fetchJSON);

Promise.all(itemPromises)  
  .then(function(results) {
     // we only get here if ALL promises fulfill
     results.forEach(function(item) {
       // process item
     });
  })
  .catch(function(err) {
    // Will catch failure of first failed promise
    console.log("Failed:", err);
  });
```
Keep in mind, a failure (rejection or thrown exception) of any of the Promises in the array passed to `Promise.all()` will cause the Promise it returns to be rejected.

Sometimes, we don't need to wait on all the Promises in our array; but we simply want to get the results of the first Promise in the array to fulfill. We can do this with `Promise.race()`, which, like `Promise.all()`, takes an array of promises; but unlike `Promise.all()` will fulfill its returned Promise as soon as the first Promise in that array fulfills.

As an example, let's say we want to fetch JSON from a url to process. However, we don't want to wait forever if that url is slow to respond to our request. In that case, we just want to use a default value instead.

We can accomplish this as follows:
```
// A Promise that times out after ms milliseconds
function delay(ms) {  
  return new Promise((resolve, reject) => {
    setTimeout(resolve, ms);
  });
}

// Which ever Promise fulfills first is the result passed to our handler
Promise.race([  
  fetchJSON('http://www.api.com/profile/currentuser'),
  delay(5000).then(() => { user: 'guest' })
])
.then(function(json) {
   // this will be 'guest' if fetch takes longer than 5 sec.
   console.log("user:", json.user);  
})
.catch(function(err) {
  console.log("error:", err);
});
```
With the `delay()` function above, we're simply returning a new Promise that resolves (fulfills) with no value, since we just care about the timing, after a given number of milliseconds. We then attach a handler to that returned Promise to just return our default user object.

## ES6 Promises in Summary

These are the basics of the ES6 Promise specification in a nutshell.

1. Promises give us the ability to write asynchronous code in a synchronous fashion, with flat indentation and a single exception channel.
2. Promises help us unify asynchronous APIs and allow us to wrap non-spec compliant Promise APIs or callback APIs with real Promises.
3. Promises give us guarantees of no race conditions and immutability of the future value represented by the Promise (unlike callbacks and events).

But, Promises aren't without some drawbacks as well:

1. You can't cancel a Promise, once created it will begin execution. If you don't handle rejections or exceptions, they get swallowed.
2. You can't determine the state of a Promise, ie whether it's pending, fulfilled or rejected. Or even determine where it is in it's processing while in pending state.
3. If you want to use Promises for recurring values or events, there is a better mechanism/pattern for this scenario called streams.

## Promise Anti-Patterns

These anti-patterns, or bad use cases, can be seen in plenty of code. I've been guilty of some of them in the past, as likely you have too. It's ok, the first goal is to understand the basics of Promises (which we did in our previous post); and the second is to just acknowledge what practices don't really fit with the idea and implementation of Promises so we don't perpetuate them in the future.

### #1 Treating Promises as fancy Callbacks

If you're coming from the land of using callbacks, as many of us have, then it's easy to fall back into the routine of just treating Promises like they are glorified callbacks.

For instance, the following code resembles usual callback style code where you would do `somethingAsync(function(err, result));` so you just go ahead and use the form below taking advantage of `.then()`'s ability to take a success and an error handler.
```
somethingAsync().then(function(result) {  
    // handle success
},
function(err) {  
    // handle error
});
```
This is just awkward, given that Promises are implemented to allow a single channel for errors, you almost never want to use the `.then(successFn, errorFn)` form. Rather, it's more idiomatic, and cleaner to express the above to take advantage of the channel that `.then` provides in control flow.
```
somethingAsync()  
  .then(function(result) { 
    // handle success 
  })
  .catch(function(err) {
    // handle error
  });
```
Using `.then(successFn, errorFn)` can also lead to other problems, such as when nesting Promises (which is almost never needed as well).
```
firstThingAsync().then(function(result1) {  
    secondThingAsync().then(function(result2) {
        // do something with result1 and result2
    });
},
function(err) {  
   // Errors from secondThingAsync() don't end up here!
});
```
Since you need to do something with the results of both Promises, you decided to use nesting to create a closure around the first results. However, any error or exception occurring in the `secondThingAsync()` call or its own Promise chain won't be caught by your error handler in the second parameter to `firstThingAsync().then()`. Those errors just get swallowed and never seen.

### #2 Nested Promises

Let's take a look at our previous example again, which has another Promise call nested inside the `.then` handler of a first Promise call due to the dependency between the two.
```
firstThingAsync().then(function(result1) {  
  secondThingAsync().then(function(result2) {
    // do something with result1 and result2
  });
},
function(err) {  
  // Errors from secondThingAsync() don't end up here!
});
```
The problem here is that we need to do something with the results of both Promises (`firstThingAsync` and `secondThingAsync`). We can actually resolve this using `Promise.all()`.
```
Promise.all([firstThingAsync, secondThingAsync])  
  .then(function(results) {
    // do something with result1 and result2
    // available as results[0] and results[1] respectively
  })
  .catch(function(err) { /* ... */ });
```
`Promise.all()` allows us to pass an array of promises to execute; only when they are all fulfilled does it pass the results on, as an array, to any handler. And, by moving the error handler out to a final `.catch()` we can now handle any errors from either Promise or the inline expression handler.

But this gets complicated if the second Promise function needs the results of the first Promise as a parameter. How do we handle that while still retaining a shallow call chain? Wouldn't we have to nest the Promises again to pass the results of the first to the second? Not necessarily.
```
firstThingAsync()  
  .then(function(result1) {
    return Promise.all([result1, secondThingAsync(result1)]); 
  })
  .then(function(results) {
    // do something with results array: results[0], results[1]
  })
  .catch(function(err){ /* ... */ });
```
In this case we can still use `Promise.all()`; but we use it from a wrapper handler that lets us pass on the first results along with the second Promise that needs to use the first results as a parameter. Remember, `.then` handlers can return Promises too, not just values.

### #3 Deferred Anti-Pattern

For those of us familiar with jQuery's implementation of Promises and their Deferred objects, it might be hard to recognize this as an anti-pattern. But, the Promise/A+ spec clearly defines how Promises work and there's really no need to use a Deferred, when you have an actual Promise already.

For example, you are building an API that allows the caller to pass in a function that should run asynchronously and the API function will further handle its results. We'll use jQuery's deferred in the example.
```
// pseudo API implementation
var url = 'http://www.api.com/v1/widgets';  
function apiGetSomething(callerGetFn) {  
  callerGetFn(url).then(function(results) {
     // do something further with results
  }
}

// Caller
function getSomethingAsync(url) {  
  var deferred = $.Deferred();
  $.getJSON(url).then(function(json) {
    // do some stuff ...
    deferred.resolve(JSON.parse(json));
  });
  return deferred.promise();
}

apiGetSomething(getSomethingAsync);  
```
The `deferred` object being created is superfluous here, we can simply use a real Promise and return it. If using a third-party Promise-like, non-spec compliant library (like jQuery) you can wrap or 'promisify' their API call (most Promise libraries offer a way to do this as well).
```
// Wrap the $.getJSON() call to return a real Promise
// properly handling rejection with the available `.fail` method
var fetchJSON = function(url) {  
  return new Promise((resolve, reject) => {
    $.getJSON(url)
      .done((json) => resolve(json))
      .fail((xhr, status, err) => reject(status + err.message));
  });
} 
```
Now, we can simply create and return the Promise in our called function and get rid of the deferred object:
```
// Caller
function getSomethingAsync(url) {  
  return fetchJSON(url).then(function(json) {
    return JSON.parse(json);
  });
}

apiGetSomething(getSomethingAsync);  
```
There are likely very rare occasions where you would need to use a deferred. I can't think of one; but if you can, leave it in the comments for me.

Even the `delay()` method that wraps `setTimeout` mentioned by Petka Antonov on the Bluebird anti-patterns wiki can be done without using a Deferred object.
```
function delay(ms) {  
  return new Promise(function(resolve, reject) {
    setTimeout(resolve, ms);
  });
}
```
But, I agree with Petka in that if you have a third-party library api that has a function that can't be generically wrapped using your Promise library, it is likely an implementation issue and poor design of the API and you should likely report it so they can fix the issue.

## Reminders and Good Ideas

We covered quite a few anti-patterns in ES6 Promises above; and it's time to get cheery again and stop talking about how bad our code has been up until now.

The following items are a set of reminders and best practices to keep in mind when working with Promises. These are just a handful; but they're the ones I need to recall when writing code, so I'm making a note of them here in the hopes that they help you as well.

### Don't forget to .catch

Remember, we want to take advantage of Promise's single flow of data and exceptions; and, ensure we don't let any errors get swallowed or dropped on the floor.

Avoid the `.then(successFn, errorFn)` pattern and keep your Promise chains flat with a trailing `.catch()` to properly handles errors. If you're over confident of your code's fulfillment, you'll end up missing something. If nothing else, just use a common default `.catch()` so at least they show up in the console.
```
doThing()  
  .then(doNextThing)
  .then(doAnotherThing)
  .catch(console.log.bind(console));  // just catch everything here
```

### Avoid side-effects

Don't make assumptions about how long asynchronous code will take within a Promise before fulfilling. Your `.then` handlers should return something specifically.
```
doFirstThingAsync().then(function(result) {  
   doSecondThingAsync(result);
})
.then(function() {
  doThirdThingAsync();  // did doSecondThingAsync() resolve?
});
```
The `doSecondThingAsync()` Promise has likely not resolved by the time your `.then()` handler executes. You should always return one of the following from your `.then` handlers:
* a new Promise - which would solve our case above
* a synchronous value or `undefined`
* or, throw an Error or Exception

Doing so allows us to correct the previous assumption by returning `doSecondThingAsync()` which itself is a Promise.
```
doFirstThingAsync().then(function(result) {  
   return doSecondThingAsync(result);
})
.then(function() {
  doThirdThingAsync();  // doSecondThingAsync has resolved?
});
```

### Don't forget about immediately resolved/rejected Promises

The ES6 Promise spec defines two functions that can be useful sometimes for creating immediately resolved or rejected Promises using a static value: `Promise.resolve()` and `Promise.reject()`.

These can be useful for handling synchronous code that might throw an error that needs to be used in a Promise chain.
```
function makeSyncAsync() {  
  return Promise.resolve().then(function(){
    // execute synchronous code that might throw
    return value;
  });
}
```

### Executing Promises in Series

We've seen `Promise.all()` as a way to execute a list of Promises in parallel, waiting for all of them to fulfill before continuing processing. This is handy if you're building Promises dynamically and don't know exactly how many you might be executing. But what if we don't want to run in parallel; but instead run in series, each Promise chained to the previous and receiving its results?
```
// Promise returning functions to execute
function doFirstThing(){ return Promise.resolve(1); }  
function doSecondThing(res){ return Promise.resolve(res + 1); }  
function doThirdThing(res){ return Promise.resolve(res + 2); }  
function lastThing(res){ console.log("result:", res); }

var fnlist = [ doFirstThing, doSecondThing, doThirdThing, lastThing];

// Execute a list of Promise return functions in series
function pseries(list) {  
  var p = Promise.resolve();
  return list.reduce(function(pacc, fn) {
    return pacc = pacc.then(fn);
  }, p);
}

pseries(fnlist);  
// result: 4
```
Note that the functions in our list are essentially "factories" that return a Promise. We don't want to pass an array of Promises directly to our `pseries()` method, because as soon as a Promise is created it begins executing. Had we done that, we couldn't guarantee the execution order in series, as we need to be able to pass a function to the `.then` inside our reduce as we chain each Promise to the previous one.

Had we passed Promises directly, the results would not be what we expect at all:
```
// list of Promises, not factories now
var fnlist = [ doFirstThing(), doSecondThing(), doThirdThing(), lastThing() ];

pseries(fnlist);  
// result: undefined
```

## Summary

We've covered a number of anti-patterns and gotchas when using ES6 Promises above; as well as a number of good practices to keep in mind. If you have questions regarding any of the details of the Promise spec or the functions above, refer to my previous post on ES6 Promise Basics and check out the resources listed below.

