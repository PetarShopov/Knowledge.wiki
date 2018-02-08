The **Event Loop** is a queue of callback functions. When an async function executes, the callback function is pushed into the queue. The JavaScript engine doesn't start processing the event loop until the code after an async function has executed. Event Loop handles the execution of multiple chunks of your program over time, each time invoking the JS Engine.

This means that the JS Engine is just an on-demand execution environment for any arbitrary JS code. It’s the surrounding environment that schedules the events (the JS code executions).

So, for example, when your JavaScript program makes an Ajax request to fetch some data from the server, you set up the “response” code in a function (the “callback”), and the JS Engine tells the hosting environment:
“Hey, I’m going to suspend execution for now, but whenever you finish with that network request, and you have some data, please call this function back.”

The browser is then set up to listen for the response from the network, and when it has something to return to you, it will schedule the callback function to be executed by inserting it into the event loop.

Let’s look at the below diagram:

![Event Loop](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Event%20Loop/EventLoop.png)

And what are these Web APIs? In essence, they are threads that you can’t access, you can just make calls to them. They are the pieces of the browser in which concurrency kicks in. If you’re a Node.js developer, these are the C++ APIs.

So what is the event loop after all?

The Event Loop has one simple job — to monitor the Call Stack and the Callback Queue. If the Call Stack is empty, it will take the first event from the queue and will push it to the Call Stack, which effectively runs it.

Such an iteration is called a tick in the Event Loop. Each event is just a function callback.
```
console.log('Hi');
setTimeout(function cb1() { 
    console.log('cb1');
}, 5000);
console.log('Bye');
```
1. The state is clear. The browser console is clear, and the Call Stack is empty.
2. console.log('Hi') is added to the Call Stack.
3. console.log('Hi') is executed.
4. console.log('Hi') is removed from the Call Stack.
5. setTimeout(function cb1() { ... }) is added to the Call Stack.
6. setTimeout(function cb1() { ... }) is executed. The browser creates a timer as part of the Web APIs. It is going to handle the countdown for you.
7. The setTimeout(function cb1() { ... }) itself is complete and is removed from the Call Stack.
8. console.log('Bye') is added to the Call Stack.
9. console.log('Bye') is executed.
10. console.log('Bye') is removed from the Call Stack.
11. After at least 5000 ms, the timer completes and it pushes the cb1 callback to the Callback Queue.
12. The Event Loop takes cb1 from the Callback Queue and pushes it to the Call Stack.
13. cb1 is executed and adds console.log('cb1') to the Call Stack.
14. console.log('cb1') is executed.
15. console.log('cb1') is removed from the Call Stack.
16. cb1 is removed from the Call Stack.
![Event Loop](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Event%20Loop/EventLoop2.gif)

It’s interesting to note that ES6 specifies how the event loop should work, meaning that technically it’s within the scope of the JS engine’s responsibilities, which is no longer playing just a hosting environment role. One main reason for this change is the introduction of Promises in ES6 because the latter require access to a direct, fine-grained control over scheduling operations on the event loop queue (we’ll discuss them in a greater detail later).










