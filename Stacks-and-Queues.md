## Stack

You can think of a stack just like a stack of things in real life. For example, if you had a stack of papers on your desk, the first piece of paper you would pull off of the stack would be the one on top of the stack. If you were to put more papers on the stack, the last one you put on the stack (the one of top) would also be the first one that you take off of a stack.

The stack data structure works in the same way. It is a **Last In First Out (LIFO)** data structure. So the last thing you placed on the stack is the first thing that you can take off of the stack.

Commonly, a stack only has a few operations that can be preformed:

* **pop** - Take something off of the top of the stack. In the example below, 1 will be removed from the stack because it is on top (the last element added).
* **push** - Add something to the top of the stack. In the example below, 55 is being pushed onto the stack. A stack is always last in, first out, so the 55 goes on top of the stack.
* **size or length** - How many elements are in the stack

### Real World Examples of Stacks

Although the stack is a pretty simple data structure, it is used quite frequently in programming. Let's examine some real world use cases for stacks and think about what kinds of problems we can solve with them.

**Call Stack** - in JavaScript (and in computer science in general), the call stack is used to keep track of functions that are being executed or have been executed.

**Backtracking** - for certain kinds of algorithms (especially ones we will examine in a later section on Binary Search Trees), remembering information in a certain order can easily be achieved using a stack. You can read more about backtracking here

**The back button in the browser** - think about how this might work! Every time that you view a page, the previous URL get's added to a stack. If you click the back button that URL will be visited and popped off the stack. Try to visualize or diagram this example, it will help solidify your understanding quite a bit. Stacks are also very helpful for implementing an undo feature.

**Calculations** - calculators and specific kinds of notations (like this one), can be implemented using stacks to keep track of numbers and operations. When the = button is pressed (or other buttons to calculate values), certain values are popped off the stack.

### Naive Stack Implementation

Here is a very simple implementation of a stack in JavaScript:
```js
function Stack() {
    this.stack = [];
}

Stack.prototype.push = function(val) {
    this.stack.push(val);
}

Stack.prototype.pop = function() {
    return this.stack.pop();
}

Stack.prototype.length = function() {
    return this.stack.length;
}
```
Although this implementation is very simple and it enforces the **LIFO** property of a stack, it is not the most efficient. As we learned earlier, the push operation on an array is **O(n)**. A better implementation would be to use a doubly linked list to implement the stack. That way, pushing and popping operations would always be constant time, **O(1)**. You could also use a singly linked list, since its `unshift` and `shift` operations would mimic the push and pop of a stack.

## Queues

An example of a queue data structure is a line in a grocery store. The first person in line is the first person served. Each subsequent person is served in priority order. If you want to be served, you must add yourself to the end of the line.

In general, a queue is considered a **First In, First Out** data structure, or a **FIFO** data structure. It maintains an order and the first element added or **enqueued** to the queue is the first that will be returned or **dequeued**.

**Common queue operations:**

* **enqueue** - Add an item to the back of the line. In the image below 2 is enqueue'ed into the queue and added to the back of the queue.
```js
front [-30,20,2] back   => enqueue(2)
```
* **dequeue** - Return the first element in the queue. In the example below, -30 was the first element, so it is the element that is returned when dequeue is invoked.
```js
front -30 <-[20,2] back   => denqueue()
```
* length - How many elements are in the queue.

### Real World Examples of Queues

**Prioritization** - One of the most common use cases for a queue is when priority is important. Let's imagine your web site has thousands of requests a second. Since you cannot service all requests at the same time, you might implement a first-come-first serve policy by time of arrival. To manage the priority and ordering of requests, a Queue would be the most ideal data structure to use. Similarly in a multitasking operating system, the CPU cannot run all jobs at once, so jobs must be batched up and then scheduled according to some policy. Again, a queue might be a suitable option in this case. Finally, queues are commonly used with scheduling jobs for printers, where the first job to be enqueued is the first to be print.

**Searching Algorithms / Traversal** - for certain kinds of algorithms (especially ones we will examine in a later section on Binary Search Trees), remembering information in a certain order can easily be achieved using a queue. Queues can also be used with maze algorithms to keep track of options that have not yet been explored.

**Job/Process Scheduling** - Very commonly when background jobs are being run, there is a queue that manages the order in which these background jobs are coming in and how they are being processed. Very commonly, in memory databases like Redis are used to manage these processes.

### Naive Queue Implementation
```js
function Queue() {
    this.queue = [];
}

Queue.prototype.enqueue = function(val) {
    this.queue.push(val);
}

Stack.prototype.dequeue = function() {
    return this.queue.shift();
}

Stack.prototype.length = function() {
    return this.queue.length;
}
```
The queue implementation above enforces the FIFO property of a queue, but again it is not the most efficient implementation. Both **enqueue** and **dequeue** are **O(n)** operations. To make both operations constant time, you could implement the queue with a doubly linked list.
