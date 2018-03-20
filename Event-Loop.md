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
```js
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

## What about asynchronous code in JavaScript?

Javascript is single threaded. All asynchronous code in JavaScript is based on Web APIs that are provided by the browser. These vary on functionality and purpose, but all of them provide the possibility of executing a callback function. We could distinguish two groups of such APIs.

The first big group comprises the APIs that fires a callback after some work is done. It could be handling AJAX request, an **onload** handler within the DOM or maybe a web worker response. The callback is fired as when something changes, and the purpose of this callback is to react on this changes. When a callback must be executed, it is added to the Event handlers queue.

The second group includes the **setTimeout(callback, time)** and **setInterval(callback, time)** functions. For those who never faced these function I should explain:

* **setTimeout** – runs a callback once after specified amount of time
* **setInterval** – runs a callback at a specified time interval

These functions are not reacting to changes, but just running our code. One of their main purpose is to provide us the means of breaking synchronous execution into asynchronous parts. It is important to remember that these functions don’t guarantee that callback will be executed after the amount of time that you specify. They do guarantee that callback will be added to the Event handlers queue, but, as we know, it could already have handlers waiting for execution. So, “time” argument should be treated as “not earlier than, but after the specified time”.

## How to achieve parallelism in JavaScript

I’ve already mentioned that JavaScript is single-threaded in the same execution context. Because of that we have two options to achieve parallelism in JavaScript.

The first one option is pseudo-parallelism based on setTimeout function. Its main idea is to unblock user interaction with the interface, but, at the same time, execute logic that is needed to be executed. This approach is based on breaking execution into parts. The following code demonstrates an implementation of this approach.

```js
function appendResult(result) {
    var div = document.createElement('div');
    div.innerText = result;
    results.appendChild(div);
}
 
function calculatePi(pi, n) {
    for (; ; n += 4) {
        pi = pi + (4 / n) - (4 / (n + 2));
 
        if ((n - 1) % 20000000 == 0) {
            appendResult(pi);
            setTimeout(function () {
                calculatePi(pi, n + 4);
            });
            return;
        }
    }
}
 
startCalculation.onclick = function () {
    calculatePi(0, 1);
}
```

The second option is to use WebWorkers. WebWorkers represent the concept of parallel threads in JavaScript, but with some limitations:In this example, the calculation is divided into separate blocks so that the user could interact with the interface between the executions of these blocks.

* It isn’t possible to access DOM elements inside the web worker instance. Actually you are forbidden to pass any kind of reference to the DOM structure and its related functions.
* Communication with the worker is based on messages via the postMessage() method and “message” event.
* There are no window, document and parent objects inside the worker.
 
All these limitations are added to block any possibility of changing the DOM, which isn’t thread-safe, from inside the workers. The main usage of workers is for heavy background calculations. The following example shows how to use a worker for π calculation:
```js
// Some magic to run function as WebWorker
var workerBlob = new Blob(["(" + worker.toString() + ")()"], { type: 'text/javascript' }),
    workerInstance;
 
startButton.onclick = function () {
    if (workerInstance) {
        workerInstance.terminate();
    }
 
    output.innerHTML = "";
    workerInstance = new Worker(URL.createObjectURL(workerBlob));
    workerInstance.onmessage = function (e) {
        output.innerHTML += "<div>" + e.data + '</div>';
    };
    workerInstance.postMessage(null);
};
 
function worker() {
    onmessage = function (e) {
        var pi = 0,
              n = 1;
        for (var n = 1; ; n += 4) {
            pi = pi + (4 / n) - (4 / (n + 2));
 
            if ((n - 1) % 200000000 == 0) {
                postMessage(pi);
 
            }
        }
    };
}
```
If you need to process a big amount of data or to make some heavy calculations and there is no need to support the old versions of browsers, then I would recommend you to use **WebWorkers**, because of their performance and real implementation of parallelism. But, if you just need to handle a collection of objects and you can sacrifice some time to unlock interface for user interaction, then you can use pseudo-parallelism based on **setTimeout**.

## Conclusion

Answering the question, JavaScript is single-threaded in the same context, but browser Web APIs are not. Also we have possibility of simulating parallelism by using **setTimeout** function or, with some limitations, by the use of the real parallelism provided by **WebWorkers**.






