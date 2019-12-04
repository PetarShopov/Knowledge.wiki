## Arrays

### How Are Arrays Stored in Memory

Every piece of data in your program needs to be stored somewhere so that your program can access that data. The location of each piece of data in your machine is referred to as the data's memory address. You can think of memory addresses as bins to put our values in. Each slot in memory has a memory address, and each slot can hold data.

One of the most important defining characteristics about arrays is that they are stored in memory contiguously. This means that adjacent elements in the array have adjacent memory addresses.

Let's look at a simple example. Suppose you have an array like the following:
```js
var arr =  [5,12,2,30,8];
```
We can think of memory addresses as defined by some numerical id. The fact that the array is stored contiguously means that it will be stored in memory like this (the top row corresponds to memory addresses):
```
3506	3507	3508	3509	3510	3511	3512	3513	3514	3515	3516
....	5	12	2	30	8					....
```
You can consider memory access to be constant time in your program, so every time you look up an variable, the process is constant time. But what about an array? An array saves the memory address of where the array starts. In other words, the program knows where index O of the array is stored in memory. And since arrays are contiguous, accessing an element by an index is also constant time because looking up a value at an index is just doing some simple math with memory addresses.

For example, suppose you want to access the element at index 3 in the array. In this case, your computer knows that the element at index 0 is stored at memory address `3507`; therefore, the element you're looking for must be at address `3507 + 3 = 3510`.

No matter what element you're trying to access, your computer can always start at the beginning of the array, shift the memory address by some amount based on the index, and then access the element you requested. These are all constant-time operations.

**TAKE AWAY**: All array access is **constant time**, or **O(1)**.

For example, arr[0] and arr[4] are both constant time operations that are very similar to simple variable lookups.

### How Do Arrays Grow?

Let's look at our array example again:
```js
var arr =  [5,12,2,30,8];
```
Storage in memory:
```
3506	3507	3508	3509	3510	3511	3512	3513	3514	3515	3516
....	5	12	2	30	8					....
```
When memory is allocated to store an array, it is often stored on the heap. However, there are many other variables that are also being placed on the heap. Numbers, objects, strings, and other data types may all be on the heap as well. All of these different types of data will be stored in memory alongside the array we care about. So when the array is created, your JavaScript interpreter must decide how large to make the array's contiguous space in memory. Let's say in this example, the interpreter chose to allocate 9 memory slots. This means that as long as our array has fewer that nine elements in it, it can live in memory starting at address 3507.

Now, let's say the program does the following:
```js
arr.push(3); // 6
arr.push(13); // 7
arr.push(14); // 8
arr.push(50); // 9
arr.push(35); // 10 -- longer than the allocated space in memory!
```
Everything is fine, until the line `arr.push(35)`. At this point the JavaScript interpreter has run out of allocated heap space. So in order to complete the push, the interpreter must allocate more contiguous space (more than 9 slots), copy over every element of the array to the new memory addresses, and then put the new element (35 in this case) into the array.

So even though array access is constant time, the push operation can be **O(n)** if we run out of available space at the existing starting point in memory. Sometimes this operation is referred to as being amortized **O(1)**. This is because JavaScript is setting aside a certain amount of space when the array is created, so that up to a point the push operation will be constant. But if you exhaust that available space in memory, the entire array will need to be copied somewhere else.

### Big O Runtime of Common Operations
Now that we know how an array is stored, we can fully analyze the runtime of an array:
```
Operation	Runtime
Accessing an element with an index	O(1)
push / unshift	                        O(n)
pop	                                O(1)
find	                                O(n)
remove (using splice)	                O(n)
```
Find is O(n) because in the worst case all elements in the array must be iterated over to find the element you are looking for.

Remove is also O(n) because an array must remain contiguous, so if an element is removed, all elements after it must be shifted down 1, which is a O(n) operation.

## Singly Linked Lists

### Linked Lists vs Arrays

In the previous chapter we saw how arrays are stored in memory contiguously. That property makes arrays great for accessing elements at an arbitrary index. But we saw that there's a downside with this approach as well: because arrays have to be stored contiguously in memory, in general they are **O(n)** for operations like remove, insert, and push.

This means that if the size of your data set is going to be changing significantly, an array may not be the best way to store data. In this case, there's another data structure that may be more appropriate: **a linked list**.

So what's a linked list? A linked list is an ordered list of data, just like an array. The difference between the two is how a linked list is stored in memory. A linked list is not stored contiguously. Instead, a linked list stores the data for a particular index as well as a pointer to the next element in the list.

For example, suppose we had a linked list with the following elements in it: `8, 6, 20, -2`. We've already seen that an array would need to store these values contiguously in memory. But a linked list can store the values in any order, provided each memory address contains not only a value, but also a pointer to the memory address containing the next value! In the present example, the list might be stored in memory like this:
```
3506	3507	   3508	     3509   3510       3511	3512	3513     3514   3515    3516
....	-2, null   8, 3513   ....   20, 3507   ....	....	6, 3510	 ....	....	....
```
Notice that each cell has the data for the element plus a reference to the memory slot for the next element in the list.

If you start with the first element in the list, often referred to as the **head**, and follow the links to the next element, you will end up with a ordered list, just like an array!

### Linked List Advantages, Disadvantages

**Advantage** - O(1) shift, unshift operations. Since a linked list is not stored contiguously, each node only takes up one memory slot at a time. Therefore, doing operations like shift are always constant time. Moreover, if you keep a reference to the last element (also known as the tail) of the list, pushing is also a constant time operation. And in a doubly linked list, which we'll discuss later, popping is constant time too.

**Disadvantage** - O(n) element access. A linked list is not stored contiguously and we only have a reference to the head (and possibly the tail) node. That means that finding an element at a specific index requires iterating through the list until that node is reached. This is a O(n) operation, but it is a constant time operation in an array.

### Linked List Vocabulary

There are some important vocabulary words to know when using linked lists:

* **Node**: each element in the list is called a node
* **Head**: the first element in the list
* **Tail**: the last element in the list
* **Next**: usually referring to the pointer to the next node in the list
* **Previous**: in a doubly linked list, the pointer to the previous element in the list (more on this later)

### Singly Linked Lists

Now that we understand how linked lists are stored, let's talk about a type of linked list called a singly linked list. A singly linked list consists of nodes in which each node only has a next pointer. There is a reference to the first node, typically called the head. Optionally a tail reference might also be tracked.

The conceptual diagram below shows how a singly linked list is constructed:
```
head -> [value, next element address] -> [value, next element address] -> [value, next element address] -> null
```
Each node appears in sequential order in the diagram, but in reality the nodes are scattered all over memory (as we learned earlier). The arrow from one node to the next is a pointer that holds a reference to the next element.

A singly linked list node might be created like this in JavaScript:
```js
function Node(val) {
    this.val = val;
    this.next = null;
}
```
The code below shows how to create the list that was diagramed above:
```js
var head = new Node(30);
head.next =  new Node(-85);
head.next.next = new Node(10);
head.next.next.next = new Node(0);
head.val;  // evaluates to 30
head.next.next.val;  // evaluates to 10
```
The singly linked list has some drawbacks. For example, if you wanted to access an element that was 2nd to last in the list, you would have to start from the front of the list and iterate through each item. Also, an operation like pop is O(n) because you must iterate from the front to find the element before the last.

To solve some of these problems, you could use a doubly linked list. But let's not get ahead of ourselves. Before learning about a new data structure, let's practice implementing some common methods on singly linked lists.

## Doubly Linked Lists

A doubly linked list is a type of linked list that has both a next reference and a previous reference for each node. This allows iteration in both directions: forward and backward. Typically a doubly linked list would also have a head reference and a tail reference.

Below is a conceptual diagram of a doubly linked list:
```
head/null -><- [value, next element address] -><- [value, next element address] -><- null/tail
```
### Doubly Linked List Advantages, Disadvantages, and Differences

**Advantage** - O(1), constant time push, pop operations. Since a linked list is not stored contiguously, each node only takes up one memory slot at a time. Therefore, doing operations like push are always constant time (assuming you have a reference to the last element in the list, or the tail) because the entire list does not need to be copied over. Only the pointer of the last node in the list needs to be updated.

**Disadvantage** - O(n) element access. A linked list is not stored contiguously and we only have a reference to the head (and possibly the tail) node. That means that finding an element at a specific index requires iterating through the list until that node is reached. This is a O(n) operation, but it is a constant time operation in an array.

This looks exactly like a singly linked list! So where is the difference? If we think about how elements are accessed in a singly linked list, if they are not at the beginning, we need to traverse through the entire list. This is not the case with doubly linked lists!

Since we have the ability to access a previous node in a doubly linked list, we can write a more efficient way to find nodes by either starting from the beginning or end and reduce the amount of traversing by half! The only tradeoff here is that a doubly linked list will consume more memory than a singly linked list because of the additional references to previous nodes.

### Implementation in JavaScript

If you were to implement the list in JavaScript, a Node and DoublyLinkedList constructor function would be:
```js
function Node(val) {
    this.val = val;
    this.next = null;
    this.prev = null;
}
```
Creating a small list using the Node constructor:
```js
// Creating a doubly linked list with 1 element plus a head a tail reference
var head = new Node(30);
var tail = head;

// Adding -85
var newNode = new Node(-85);
tail.next = newNode;
newNode.prev = tail;
tail = newNode;

// Adding 10
newNode = new Node(10);
tail.next = newNode;
newNode.prev = tail;
tail = newNode;
```
Note that because we keep a reference to each node's previous node, pop is O(1) on doubly linked lists, while it is O(n) on singly linked lists. Finding a node by its index is also faster with a doubly linked list, since you can choose to traverse the list either from the front (for nodes in the first half) or from the back (for nodes in the second half). However, the complexity of finding a node by index is still O(n) - remember, big O notation doesn't care about constants, and cutting the runtime of a linear algorithm in half still results in a linear algorithm!
