## Async Code in a Nutshell

So what are all these things about? Handling asynchronous code! But what is asynchronous (async) code to begin with? Consider this example.
```js
const getUser = () => {
  setTimeout(() => {
    return {name: 'Max'}
  }, 2000);
};

const user = getUser(); // This doesn't actually fetch the user
console.log(user.name); // This won't work
```
**This code won't work!** We have a (ES6 arrow) function which executes `setTimeout()` and then tries to return an object after 2 seconds. That doesn't work because the `getUser()` function gets executed and its result gets used immediately. The immediate return value of the function is `void` though. Returning something after 2 seconds won't work. The same would be the case for functions where you reach out to a web server, access the file system or do something else which isn't finished immediately.

The reason why it doesn't work is that JavaScript code runs in a non-blocking way. That means, that it won't wait for `async` code to execute and return a value - it will only execute line for line until it's done. We can of course still work with asynchronous operations, it just doesn't work as attempted in the above code snippet.

## Callbacks to the Rescue!

Since the above code doesn't work like that, we need to change something. Callbacks are the oldest way of working with data once it's there and continuing execution of the other code whilst the async code is executing.

Here's the revised code.
```js
const getUser = (cb) => {
  setTimeout(() => {
    cb({name: 'Max'});
  }, 2000);
};

getUser((user) => {
  console.log(user.name); // Prints 'Max' after 2 seconds
})
```
What changed? We're now not returning anything in getUser() - it wouldn't have worked anyways!

Instead, we now pass a callback function to getUser(). Inside getUser(), this callback function is received as a normal function argument and executed once the timer completes. The cool thing is, that we can now also pass an argument to the callback function.
```js
const getUser = (cb) => {
 setTimeout(() => {
    cb({name: 'Max'}); // <- Passing an argument to the callback function
  }, 2000);
};
```
Why is this helpful? It allows us to pass data to code which is defined somewhere else but which will only run once our timer completes! In the above example, it's an anonymous function but of course you could also use a named function.
```js
// Use an anonymous function
getUser((user) => {
  console.log(user.name); // Prints 'Max' after 2 seconds
})
// Alternatively, use a named function:
getUser(handleUser); // <- This also works, just make sure to NOT execute the function here (handleUser() would be wrong!)
const handleUser = (user) => {
  console.log(user.name); // Prints 'Max' after 2 seconds
};
```
Notice that code execution doesn't stop whilst waiting for the timer.
```js
const getUser = (cb) => {
  setTimeout(() => {
    cb({name: 'Max'});
  }, 2000);
};
getUser((user) => {
  console.log(user.name); // Prints 'Max' after 2 seconds
})
console.log('This prints before "Max" gets printed!'); // <- This does indeed print before 'Max'
```
So ... callbacks are pretty awesome, right? We can postpone code execution and work with data once we actually got it. And we don't even block the execution of our main program.

## Welcome to Callback Hell

Unfortunately, it's not that easy. The idea behind callbacks indeed isn't bad and there is a reason why it's still getting used all over the web. But when working with a lot of dependent asynchronous operations, you quickly end up in callback hell. Consider this example.
```js
const checkAuth = (cb) => {
  // In reality, you of course don't have a timer but will probably reach out to a server
  setTimeout(() => {
    cb({isAuth: true});
  }, 2000);
};
const getUser = (authInfo, cb) => {
  if (!authInfo.isAuth) {
    cb(null);
    return;
  }
  setTimeout(() => {
    cb({name: 'Max'});
  }, 2000);
};
checkAuth((authInfo) => {
  getUser(authInfo, (user) => {
    console.log(user.name);
  });
});
```
This part here is pretty bad:
```js
checkAuth((authInfo) => {
  getUser(authInfo, (user) => {
    console.log(user.name);
  });
});
```
It could quickly grow to use multiple callbacks and nesting them into each other won't make your code easier to read, understand or maintain.

This problem is referred to as callback hell. It really can be a hell because you'll have a hard time changing one of your many layers of callbacks. Debugging it can be a pain and it certainly isn't readable anymore once you reach three or four levels of nesting.

Also don't forget error handling. It's not trivial to catch errors and handle them correctly when resting in callback hell. Indeed, you'll go even deeper into callback hell once you start handling different outcomes of your various asynchronous functions. Chances are, you want to run other asynchronous code if you encounter an error. Can you imagine where you'll end up with this?

## Promising a Better Future

