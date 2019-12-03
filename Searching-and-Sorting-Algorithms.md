### Searching Algorithms

A very common operation that we do when writing code is searching through data. Whether we're digging data in an array or searching through rows in a database, we are often faced with the challenge of how to search most efficiently. The simplest way of searching is an algorithm called **linear search**. **Linear search** traverses an array or list until an element is or is not found. When that element is found, the index at which that element exists is returned. If the element is not found, the algorithm returns -1. This is exactly what the **indexOf** method does for us!

So how do these algorithms perform in terms of their time complexity? This is a **linear time algorithm**, **O(n)** since it's possible that you'll need to search the entire array to find the desired element.

### Divide and Conquer Algorithms and Binary Search

It might seem like there's no way to improve linear search. After all, if you're trying to find some element among a collection of elements, how can you do better than looking at each element individually and checking whether or not it's the one you're looking for?

Indeed, in general it's hard to do better than linear search. But if you assume an extra condition on your data - namely, if you assume your data is sorted - you can sort through it much more efficiently. We can search through an array of sorted data using an algorithm called **binary search**.

Binary search is an example of a divide and conquer algorithm, because at each step you're essentially dividing the amount of data you need to look at in half. In computer science it's often easier to solve a smaller problem rather than a larger one. Divide and conquer algorithms do just that! They solve a larger problem by working on a sub-problem, often times recursively.

The idea of binary search is to continually break the problem set in half until you know your answer. The approach takes advantage of the sorted data set. This is critical - if your set isn't sorted, you **cannot** use binary search to look for elements in it. Here's some psuedocode describing the algorithm:
```js
var searchValue = 1199
index = midpoint of current array
if searchValue == value at index
   return index
if searchValue > value at index
    do binary search of upper half of array
if searchValue < value at index
    do binary search of lower half of array
```
Since this approach always breaks the problem in half, the runtime is actually **O(log(n))**, which is significantly faster than **O(n)** for a large data set.

### Basic Sorting Algorithms

#### Introduction

Sorting is an important feature to have in any programming language. Whether you want to sort an array of numbers in JavaScript, or a list of strings in Python, it's very common to have a set of data that you want to order in some way.

There are a number of well-known algorithms used to sort data. However, not all of these algorithms are created equal: some are significantly more efficient than others. In this chapter, we'll look at three algorithms that are comparatively more straightforward, even though they aren't the most efficient.

#### Bubble Sort

One of the simplest algorithms for sorting an array of elements is bubble sort. The algorithm goes as follows

* For each element in the array, compare it with the next element (the element to the right).
* If the element is greater than the value on the right, swap the two values.
* Continue to swap until you have reached the end of the array. At this point the rightmost element will be in its correct place.
* Start at the beginning of the array and repeat this process. Since the rightmost element from the last iteration is now sorted, this process will terminate earlier and earlier each time you repeat.

![Bubble Sort](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Bubble-sort.gif)

So how does the algorithm perform in terms of its time complexity? Unfortunately, the algorithm is typically **O(n^2)** because there's a nesting of loops: you run through the array, and at each iteration you have to run through a subarray of the original array. In the best case scenario, bubble sort will run at **O(n)** since only one complete iteration will be necessary.

#### Insertion Sort

Another simple algorithm for sorting an array of elements is insertion sort. The algorithm goes as follows:

* Start by picking the second element in the array (we will assume the first element is the start of the "sorted" portion)
* Now compare the second element with the one before it and swap if necessary.
* Continue to the next element and if it is in the incorrect order, iterate through the sorted portion to place the element in the correct place.
* Repeat until the array is sorted.

![Insertion Sort](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Insertion-sort.gif)

So how does the algorithm perform in terms of its time complexity? Unfortunately, the algorithm is typically O(n2) because there's a nesting of loops: you run through the array, and at each iteration you have to run through a subarray of the original array. In the best case scenario, bubble sort will run at O(n) since only one complete iteration will be necessary.

#### Selection Sort

Another simple algorithm for sorting an array of elements is selection sort. The algorithm goes as follows:

* Assign the first element to be the smallest value (this is called the minimum). It does not matter right now if this actually the smallest value in the array.
* Compare this item to the next item in the array until you find a smaller number.
* If a smaller number is found, designate that smaller number to be the new "minimum" and continue until the end of the array.
* If the "minimum" is not the value (index) you initially began with, swap the two values. You will now see that the beginning of the array is in the correct order (similar to how after the first iteration of bubble sort, we know the rightmost element is in its correct place).
* Repeat this with the next element until the array is sorted.

![Selection Sort](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Selection-sort.gif)

Just like bubble sort and insertion sort, selection sort is O(n2). In fact, it's O(n2) even in the best case; try to convince yourself why this is true.

