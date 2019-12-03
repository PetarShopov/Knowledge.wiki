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

### Intermediate Sorting Algorithms

Previous algorithms are relatively beginner-friendly when it comes to sorting algorithms, but they're also not the most efficient: all of them are typically **O(n^2)**. The algorithms we'll learn about in this chapter are more efficient. However, this efficiency comes at a cost, as the algorithms are a more complicated and tend to take more time to understand. 

#### Merge Sort

A more complex algorithm for sorting an array of elements is merge sort. Before we see the algorithm, let's visualize how it works:

![Merge sort diagram](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Merge_sort_diagram.png)

As you can see, the algorithm involves splitting the array into smaller subarrays. To be more precise, the algorithm is as follows:

* Break up the array into halves until you can compare one value with another
* Once you have smaller sorted arrays, merge those arrays with other sorted pairs until you are back at the full length of the array
* Once the array has been merged back together, return the merged (and sorted!) array

![Merge sort](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Merge-sort.gif)

So how does the algorithm perform in terms of its time complexity? Once the array has been broken down into one-element subarrays, it takes **O(n)** comparisons to get two-element merged subarrays. From there, it takes **O(n)**
comparisons to get four-element merged subarrays, and so on. In total it takes **O(log(n))** sets of **O(n)** comparisons, since the logarithm roughly measures how many times you can divide a number by 2 until you get a number that is 1 or less. Therefore, the time complexity for merge sort is **O(n log(n))**, which is significantly better than the complexity of bubble, insertion, and selection sort!

Even in the best case, merge sort is **O(n log(n))**. In the worst case, it's **O(n log(n))** too. Basically, whenever you think about merge sort, you should think **O(n log(n))**.

When trying to implement merge sort, it's helpful to first write a function that takes two sorted arrays and merges them together. Merge sort then works by splitting the array in half, recursively calling itself on each half, and then using the merge helper to merge the two sorted halves back together.

#### Quick Sort

Another more complex algorithm to use for sorting is quicksort. Unfortunately, quicksort is not the most intuitive of algorithms and has a wide range of implementations.

The algorithm is as follows:

* Pick an element in the array and designate it as the "pivot". While there are quite a few options for choosing the pivot. We'll make things simple to start, and will choose the pivot as the first element. This is not an ideal choice, but it makes the algorithm easier to understand for now.
* Next, compare every other element in the array to the pivot.
* * If it's less than the pivot value, move it to the left of the pivot.
* * If it's greater, move it to the right.
* Once you have finished comparing, the pivot will be in the right place

Next, recursively call quicksort again with the left and right halves from the pivot until the array is sorted

![Quick sort](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Quick-sort.gif)

Like merge sort, quicksort typically runs at **O(n log(n))**, and even in the best case is **O(n log(n))**. But in the worst case - if the pivot is chosen to be the leftmost element and the array is already sorted, for instance - the runtime will be **O(n^2)**.

Also like merge sort, it's easiest to implement quicksort with the aid of a helper function. This function is responsible for taking an array, setting the pivot value, and mutating the array so that all values less than the pivot wind up to the left of it, and all values greater than the pivot wind up to the right of it. It's also helpful if this helper returns the index of where the pivot value winds up.

For example, if we call this function pivot, and if we decide the pivot will always be the first element in the array, it should behave in the following way:
```
var arr = [4, 2, 5, 3, 6];
pivot(arr); // 2
arr; // [3, 2, 4, 5, 6];
```
In this code, the specifics of how the arr variable gets mutated are not important. All that matters is that 4 winds up at index 2, with 3 and 2 to the left of it (in any order), and with 5 and 6 to the right of it (in any order).