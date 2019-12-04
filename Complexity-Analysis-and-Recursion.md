-> https://www.rithmschool.com/courses/javascript-computer-science-fundamentals

## Big O Notation

Algorithms are designed to solve different problems. Often we want to see how 'fast' is our solution compared to other. This is where **Big O Notation** comes. Big O notation is a concept borrowed from mathematics that gives you an approximate upper bound on the runtime of your algorithm based on the size of the data set that the algorithm will use. 

### Rules

1. Constants are ignored
1. Smaller components are ignored
Keeping those rules in mind, the following are equivalent:
* O(500 * n) --> O(n)
* O(99999999999) --> O(1)
* O(10*n2 + 5n + 20) --> O(n^2)
* O(n * n) --> O(n^2)
* O(n*log(n) + 30000 * n) --> O(n * log(n))

Notice that in all examples, constant values are replaced with 1, and all smaller components that are added are ignored.

### Examples Big O Runtimes

**1. Constant time - O(1)**

The following functions are **O(1)** or **constant time** because the algorithm is not dependent on a variable size data set. In other words, regardless of the input size, the runtime of the algorithm will not grow beyond some constant size. (In many cases, it will be roughly the same regardless of the input).

```js
function add(num1, num2, num3) {
   return num1 + num2 + num3;
}
```
In the above example, **add** requires two addition operations. The size of the numbers doesn't affect how many additions need to be performed, so in this case the runtime isn't dependent on the size of the inputs.
```js
function sayHello() {
    for (var i = 0; i < 100; i++) {
       console.log("Hello");
    }
}
```
**sayHello** logs a message to the console 100 times whenever it is called. This function is also O(1); it doesn't even have any inputs!
```js
function logMultiples(num) {
    for (var i = 0; i < 10; i++) {
        console.log(i * num);
    }
}
```
The **logMultiples** function logs the first ten multiples of the input to the console. Regardless of the size of num, however, only the first ten multiples will ever be logged. In other words, the runtime once again does not depend on the size of the input, and this function is also O(1).

**2. Linear time - O(n)**

The following algorithms are **O(n)** or **linear time**, because the data set is iterated over approximately one time:
```js
function sayHello(numberOfTimes) {
    for (var i = 0; i < numberOfTimes; i++) {
        console.log("Hello");
    }
}
```
Unlike our previous **sayHello** function, this one takes an argument, which controls how many times **Hello** gets logged to the console. In this case, the runtime of the function should be roughly proportional to the size of **numberOfTimes**. For example, it should take roughly ten times as long to log **Hello** 1,000 times as it does to log **Hello** 100 times. Setting **numberOfTimes** equal to n, the size of the input, this means that the runtime of **sayHello** is **O(n)**.
```js
function doubleThenTriple(numbers) {
    var doubled = numbers.map(function(num) {
        return num * 2;
    });

    return doubled.map(function(num) {
        return num * 3;
    });
}
```
In the above example we map over the data set twice. So you could say the runtime is **O(n + n)** or **O(2*n)**. However, in big O notation, constants are ignored. So, **O(2*n)** is equivalent to **O(n)**. What matters is that the runtime scales in proportion to the input size, not the details of the proportional relationship.

**3. Linear time - O(n^2)**

```js
function allPairs(arr) {
    var pairs = [];
    for (var i = 0; i < arr.length; i++) {
        for (var j = i + 1; j < arr.length; j++) {
            pairs.push([arr[i], arr[j]]);
        }
    }

    return pairs;
}
```
```js
function bubbleSort(arr) {
  var len = arr.length;
  var lastSwap;
  var temp
  while (len != 0) {
    lastSwap = 0;
    for (var i = 1; i < len; i++) {
      if (arr[i - 1] > arr[i]) {
        // Swap the two elements
        temp = arr[i-1];
        arr[i-1] = arr[i];
        arr[i] = temp;
        lastSwap = i;
      }
    }
    len = lastSwap;
  }
}
```
In these two examples, within each element of the array, we are iterating over all elements again. Therefore, the runtime is **O(n * n)** or **O(n^2)**.

It's a helpful rule of thumb that in general, if you see nested loops, the runtime will be O(n^levels of nesting). In other words, a function with a single for loop will be **O(n)**, a function with a loop inside of a loop will be **O(n^2)**, a function with a loop inside of a loop inside of a loop will be **O(n^3)**, and so on. However, this rule of thumb doesn't always hold, as the following examples show:
```js
function logMultiples(n) {
    for (var num1 = 1; num1 <= n; num1++) {
        for (var num2 = 1; num2 <= n; num2++) {
            console.log(num1 * num2);
        }
    }
}
```
```js
function logSomeMultiples(n) {
    for (var num1 = 1; num1 < n=; num1++) {
        for (var num2 = 1; num2 <= Math.min(n, 10); num2++) {
            console.log(num1 * num2);
        }
    }
}
```
The first function, **logMultiples**, is **O(n^2)**. When n is 1, the function logs 1 multiple; when n is 2, the function logs 4 multiples; when n is 3, the function logs 9 multiples, and so on.

What about the second function, **logSomeMultiples**? It might seem like this function should be **O(n^2)** as well, because of the inner loop. However, the runtime of the inner loop is not proportional to n! The inner loop will run a maximum of 10 times, so it is actually an **O(1)** operation. This means that the outer loop, which is still **O(n)**, performs an **O(1)** operation for each value of num1. Therefore, **logSomeMultiples** is itself **O(n)**, not **O(n^2)**.

### Comparing Common Big O Runtimes

In the following chart the X axis represents the size of the input (size of the array of data for example) and the Y axis represents a unit of time to run the program.
```
Color	    Big O Runtime
Blue	    O(1)
Red	    O(log(n))
Green	    O(n)
Yellow	    O(n*log(n))
Purple	    O(n^2)
```

![Big O Graph](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/big_o_graph.png)

As you can see from the chart, as the input size goes up, the performance of these algorithms is dramatically different.

### Across Time and Space

So far we've only been talking about the runtime of different algorithms using Big O Notation. This is often referred to as analyzing the **time complexity** of the algorithm.

But Big O isn't just used to talk about the time it takes our programs to run; it's also used to talk about how much space (i.e. memory) our program requires. This is often referred to as analyzing the **space complexity** of the algorithm.

Very often we're concerned primarily with **auxiliary space complexity**, that is, how much additional memory does the algorithm require beyond what needs to be allocated for the inputs themselves?

Let's look at a couple of examples:
```js
function total(array) {
    var total = 0;
    for (var i = 0; i < array.length; i++) {
        total += array[i];
    }
    return total;
}
```
In this example, total takes one input, which is an array. Let's let n denote the length of the array. Note that the time complexity of total is **O(n)**, since we're looping through the array once and adding to the total. However, the space complexity is just **O(1)**, since we only require one additional unit of space, for the number stored in total.

Here's another example:
```js
function double(array) {
    var newArray = [];
    for (var i = 0; i < array.length; i++) {
        newArray.push(2 * array[i]);
    }
    return newArray;
}
```
Here, our function double takes each element of the input array, doubles it, and returns a new array of doubled values. In this case, both the time and space complexities are **O(n)**. **Space complexity** is larger in this case because we need n additional units of space: one for each element in the original array.

## Recursion

A recursive function is a function that calls itself. That sounds pretty crazy - why would we do this? Often, recursion is an alternative to iteration and in many cases it can actually be more elegant, resulting in less code that is more readable. However, it's essential to have what's called a base case in all recursive functions, as well as an understanding of the call stack. 

### Why use recursion?

Many times, recursion can solve the same problems as iteration, but in a more elegant way. Other times, recursion is **far more useful** when solving certain types of problems. Let's think about this problem:

Imagine we have an object and we're trying to figure out if a certain value exists in an object. We could easily loop through all the keys in the object and see if the value exists, but what happens when the value of a key is another object? What happens when we have something like this?
```js
var obj = {
    data: {
        info: {
            innerData: {
                moreInfo: {
                    name: "Bob"
                }
            }
        }
    }
}
```
We would need to loop over the obj variable and the data, info, innerData and moreInfo keys! Instead of writing multiple loops, we could call our function again, but with a different parameter! This idea of invoking the same function again is recursion. With recursive functions, each recursive call is different (accepts different input).

### Always have a base case

The most important thing to have in any recursive function is a base case. A base case is a terminating case that ends the recursive calls. Without a base case, your recursive function will keep calling itself until you run out of memory. What this means is that you have too many functions on the call stack and your stack "overflows".

Here's an example of a recursive function without a base case:
```js
function thisIsAProblem() {
    thisIsAProblem();
}
```
If you invoke **thisIsAProblem**, the function will call itself. But this inner function will again call **thisIsAProblem**, which will again call **thisIsAProblem**, and so on. There's never any way for this function to stop calling itself, which means the call stack will just fill up with copies of **thisIsAProblem**, and none of these functions will be able to pop off the stack. Try pasting this code in the console; you should get a **RangeError** with the message **Maximum call stack size exceeded**.

### Visualize the call stack

When going through a recursive function, always do your best to visualize the call stack. The Chrome dev tools can help with this. Whenever you call a function again, think about how you are adding it to the stack. Finally, remember that the stack is a LIFO (Last In, First Out) data structure. The last function that is placed (pushed) on the stack will be the first one removed from (popped off) the stack.

### Getting Started

Let's take a look at a recursive function that won't throw a RangeError. We will call this function **sumRange**. It will take a number and return the sum of all numbers from 1 up to the number passed in. For example, **sumRange(3)** should return 6, since 1 + 2 + 3 = 6.

You know enough JavaScript to write this function iteratively, but let's try to take a recursive approach. In order to do that, we'll need to think about a couple of things:

The base case: how do we stop this function from overflowing the call stack?
How should we call the function from within itself? (We need to make sure we do something a bit different each time so that we don't overflow the stack.)
Let's take a look at one possible solution:
```js
function sumRange(num){
   if(num === 1) return 1; 
   return num + sumRange(num-1);
}
```
The base case here is the first line inside of the function; without it, the stack will overflow (try to answer for yourself why this is the case). Then, in the second line of the function, we're calling **sumRange**, but passing in **num - 1**. This is another hallmark of recursion: when we call the function again, we typically modify the parameters of the function in some way so that we can eventually reach the base case. In this example, if the second line read return **num + sumRange(num)**, we'd once again overflow the stack (try to answer for yourself why this is the case, too).

To really understand what this function is doing, think about what's happening on the return **num + sumRange(num-1)**; line. If you call **sumRange(4)**, for instance, then this function will itself call **sumRange(3)** on this line, which will add another copy of **sumRange** to the call stack. Similarly, **sumRange** will call **sumRange(2)**, which will add yet another copy of **sumRange** to the stack. This process will continue until we reach the base case, after which these functions will start popping off of the stack.

### Scope in Recursion

To help with scope in recursion, we can create a wrapper or helper function which will be called multiple times in an outer function (to provide additional scope). This is done through a process called helper method recursion. Let's start by writing a function called all which accepts an array and a callback and returns true if every value in the array returns true when passed as parameter to the callback function. Here is an iterative solution:

### Iterative Solution
```js
function all(array, condition){
    for(var i = 0; i < array.length; i++){
        if(!(condition(array[i]))){
            return false;
        }
    }
    return true;
}

all([1,2,3,4], function(val){
    return val > 0;
}); // true

all(["1","2",3,"4"], function(val){
    return typeof val === 'string';
}); // false
```

### Helper Method Recursion

Now let's see how we could tackle this problem using helper method recursion:
```js
function allRecursive(array, condition) {
    var copy = array.slice();  
    function allRecursiveHelper(arr, cb){
        if (arr.length === 0) return true;
        if (condition(arr[0])){
            arr.shift();
            return allRecursive(arr,condition);
        } else {
            return false;
        }
    }
    return allRecursiveHelper(copy, condition);
}

var numbersArray = [1,2,3,4,5];
allRecursive(numbersArray, function(v) {
    return v > 0;
});
```
### Pure Recursion
We can also solve the problem above without using helper method recursion. This is commonly implemented by passing in smaller and smaller parameters to each recursive call. Let's see how we could tackle this problem using a single function:
```js
function allRecursive(array, condition) {
    var copy = copy || array.slice();
    if (copy.length === 0) return true;
    if (condition(copy[0])){
        copy.shift();
        return allRecursive(copy,condition);
    } else {
        return false;
    }
}

var numbersArray = [1,2,3,4,5];
allRecursive(numbersArray, function(v) {
    return v > 0;
});
```

## Dynamic Programming

Dynamic programming is a useful problem solving technique that often helps to make your programs more efficient. The basic idea is that you solve smaller problems and remember the result of those smaller problems in case you encounter them again. By remember solutions to smaller problems, you can more quickly figure out the larger problem.

### Fibonacci

The fibonacci sequence is a problem commonly taught when learning recursion. The sequence is defined by the following formulas:
```js
fib(0) = 0
fib(1) = 1
fib(2) = 1
fib(n) = fib(n-1) + fib(n-2)
```
Therefore the beginning of the sequence would be:
```
0  1  1  2  3  5  8  13  21  34  55  89...
```
After **fib(2)**, you can see that any number is simply the addition of the previous two numbers in the sequence.
To solve this problem, we can use recursion. The base cases are **fib(0)**, **fib(1)**, and **fib(2)**. Otherwise, return **fib(n-1)** + **fib(n-2)**
```js
function fib(n) {
    if (n <= 0) { return 0; }
    if (n <= 2) { return 1; }

    return fib(n - 1) + fib(n - 2); 
}
```
This implementation is easy to understand, but let's look at all of the stack frames that get created when you make a call to **fib(5)**. If you are using the sources tab with the Chrome Dev Tools, you can set a break point inside the function and examine the call stack on the right hand side.

In this case, the stack will be growing downward and each line is a stack frame. We are taking a look at the stack after the first base case is returned.
```js
fib(5), n = 5, line number 6 waiting on fib(n-1)
fib(4), n = 4, line number 6 waiting on fib(n-1)
fib(3), n = 3, line number 6 waiting on fib(n-1)
fib(2), n = 2, line number 3, RETURN 1
```
So far, **fib(3)** is waiting on **fib(2)** and it will get its result, which is 1. Now, **fib(3)** will get the result for **fib(1)** which is also, 1. Here is our new stack snapshot:
```js
fib(5), n = 5, line number 6 waiting on fib(n-1)
fib(4), n = 4, line number 6 waiting on fib(n-1)
fib(3), n = 3, line number 6, RETURNING 1 + 1
```
Now we can see, that the **fib(4)** stack frame will be getting 2 for its invocation of **fib(3)**, and the next step is to ask for **fib(2)**. But wait! We already computed **fib(2)**! Here is our next snapshot:
```js
fib(5), n = 5, line number 6 waiting on fib(n-1)
fib(4), n = 4, line number 6, RETURNING 2 + 1
```
Now **fib(5)** will get back the result 3 for the invocation of **fib(4)**, but next, it will compute **fib(3)**, which we already did!

If you continue to look at the stack for larger values of n, the computations are very redundant and the program becomes extremely slow.

If you try to compute **fib(50)**, it may already be too much for your computer to handle in a reasonable amount of time!

### Memoization vs. Tabulation

We mentioned earlier that dynamic programming is a technique for solving problems by breaking them down into smaller subsets of the same problem (using recursion). To solve problems using dynamic programming, there are two approaches that we can use, **memoization** and **tabulation**.

The idea of 'storing' the result of an expensive function (fib) is known as **memoization**. **Memoization** is implemented by maintaining a lookup table of previous solved sub-problems. This approach is also known as "top down" since you solve the solve the "top" problem first (which typically recurses down to solve the sub-problems).

When you solve a dynamic programming problem using tabulation you solve the by solving all related sub-problems first. This means that you must decide in which order to solve your sub-problems first, which adds another step, but gives you more flexibility than **memoization**. This approach is traditionally known as a "bottom up" approach since the sub-problems are calculated first. 

### Fibonacci With Dynamic Programming

**Problem:** The naive Fibonacci implementation recomputes two values of Fibonacci that we have already computed.

**Solution:** Use dynamic programming along with **memoization** to save values in a hash in order to not have to recompute values that have already been computed.

Below is the dynamic programming solution that uses **memoization** (done with an object) to store the values of fib(n). If the values are needed again, they can be looked up using **savedFib** without having to recompute them.
```js
function fib(n, savedFib={}) {
   // base case
   if (n <= 0) { return 0; }
   if (n <= 2) { return 1; }

   // memoize
   if (savedFib[n - 1] === undefined) {
        savedFib[n - 1] = fib(n - 1, savedFib);
   }

   // memoize
   if (savedFib[n - 2] === undefined) {
        savedFib[n - 2] = fib(n - 2, savedFib);
   }

   return savedFib[n - 1] + savedFib[n - 2];
}
```
Here is a solution to the same Fibonnaci problem using tabulation.
```js
function fib(n){
    // array declaration - notice that we figure out how many elements will be here before the calculations begin. This is the 'tabulation' approach so let's make a new array and fill it with 0s
    var arr = new Array(n+1).fill(0)
    // base case assignment
    arr[1] = 1;
    // calculating the fibonacci and storing the values
    for(var i = 2; i <= n; i++){
      arr[i] = arr[i-1] + arr[i-2]
    }
    return arr[n]
}
```