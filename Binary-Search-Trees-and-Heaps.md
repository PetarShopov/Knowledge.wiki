So far we have learned about arrays, linked lists, stacks, and queues. And while these are all very helpful data structures, there is another kind of data structure which allows for a faster lookup if ordered properly.

This data structure is used quite frequently to organize and is called a tree. Trees, like many of the other data structures we've seen so far, consist of collections of nodes. Unlike things like linked lists, however, nodes in a tree are organized in parent-child relationships.

If you've written JavaScript code to run in the browser, you've likely seen an example of a tree before. In fact, the DOM has a tree structure! For example, consider this HTML:
```html
<html lang="en">
    <head>
      <meta charset="UTF-8">
      <title>some html</title>
    </head>
    <body>
        <h1>Title</h1>
        <div>A div</div>
        <div>Another div</div>
    </body>
</html>
```
This HTML page can be represented as a tree. The html element represents the top node in the tree, and has two children head and body. Similarly, the head element has two children, while the body element has three:

Tree Terminology
There are a number of common terms you'll hear or read when you're learning about trees. Here are a few:

* **Root** - The top node in a tree.
* **Child** -A node directly connected to another node when moving away from the Root.
* **Parent** - The converse notion of a child.
* **Siblings** -A group of nodes with the same parent.
* **Descendant** - A node reachable by repeated proceeding from parent to child.
* **Ancestor** - A node reachable by repeated proceeding from child to parent.
* **Leaf** - A node with no children.
* **Edge** - The connection between one node and another.
* **Path** -A sequence of nodes and edges connecting a node with a descendant.
* **Level** - The level of a node is defined by 1 + (the number of connections between the node and the root).
* **Height of node** - The height of a node is the number of edges on the longest path between that node and a descendant leaf.
* **Height of tree** - The height of a tree is the height of its root node.
* **Depth** - The depth of a node is the number of edges from the tree's root node to the node.

There are many different kinds of trees used for many different purposes including database indexing, structuring systems (like your file system) and many more.

### Binary Search Trees

One type of tree is called a Binary Tree. This is a tree in which each node has at most two children. Among binary trees, the specific kind of tree that we will be looking at now is a Binary Search Tree. A binary search tree is a special kind of tree where each node is in a sorted order: all nodes to the left of a given node must have values less than the given node's value, and all nodes to the right of a given node must have values greater than the given node's value. Let's see what a BST looks like:

![Binary search tree](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Binary_search_tree.png)

Notice that in the above example, every node to the left of the root has a value less than 8; every node to the right of the root has a value greater than 8. Similarly, every node to the left of the 3 node has a value less than 3, while every node to the right of the 3 node has a value greater than 3.

### Inserting a node in a binary tree
One of the first methods to implement with a binary tree is inserting a node. The algorithm goes as follows (and can be done iteratively and recursively)

* Start at the root
* If there is nothing there, insert that node
* If the value of the node you are inserting for is less than the root go to the left node (if it exists)
* If the value of the node you are inserting for is greater than the root go to the right node (if it exists)
* Keep moving right or left until you find a node with no left or right value. Once you find that empty value, place the newly created node there.

### Finding a node in a binary tree

Now that we can insert nodes into a tree, we need to think about how to find them. The algorithm goes as follows (and can be done iteratively and recursively)

* Start searching at the root
* If the value you are looking for is less than the root go to the left node (if it exists)
* If the value you are looking for is greater than the root go to the right node (if it exists)
* Keep moving right or left until you find the node with that value, otherwise return undefined.

### Performance

Binary search trees have impressive performance characteristics since all operations can be done in O(log(n)) time on average. However, this is not always the case if a tree is unbalanced (more nodes on one side than another). The worst case runtime for a BST can be O(n) if a tree is completely unbalanced (there are much more complex data structures like AVL and Red-Black Trees which balance themselves to prevent these kinds of issues).
```
Operation	Average Runtime
search	            O(log(n))
insert	            O(log(n))
delete	            O(log(n))
space complexity    O(n)
```

## Binary Search Trees - Traversal

Now that we have figured out how to insert values into our Binary Search Tree (BST) and find values, what would happen if we wanted to find every single value in the BST? For traversing through all of the nodes in a BST, there are two common algorithms that we use, which enable us to only have to visit each node once. These two algorithms are called **Depth First Search** (DFS) and **Breadth First Search** (BFS). They each utilize a secondary data structure (a stack for DFS and a queue for BFS) in order to traverse the tree.

### Depth First Search

The algorithm behind depth first search is to search via "depth" and explore each branch of the tree as much as possible. But then the question arises, at which node do we start? Do we start at the root? Do we start at the leftmost node and go upward? Or do we start at the leftmost node and then find the next deepest left node? These distinctions might seem confusing right now, but the difference between them will be clear in a moment. These three approaches to performing depth first search have different names: **pre-order**, **in-order**, and **post-order**.

#### Pre-order

With pre-order, the algorithm is as follows:

* Start at the root node
* Check the value of the current node; if it has a value, record it
* Recursively call the pre-order function on the subtree to the left of the current node
* Recursively call the pre-order function on the subtree to the right of the current node

![Preorder](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Sorted_binary_tree_preorder.svg)

In the above example, starting at the root node, we would capture the values in this order: F, B, A, D, C, E, G, I, H.

#### In-order

With in-order, the algorithm is as follows:

* Start at the root node
* Recursively call the pre-order function on the subtree to the left of the current node
* Check the value of the current node; if it has a value, record it
* Recursively call the pre-order function on the subtree to the right of the current node

![In](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Sorted_binary_tree_inorder.svg)

In the above example, starting at the root node, we would capture the values in this order: A, B, C, D, E, F, G, H, I. Hence the name: the letters are in order!

#### Post-order

With post-order, the algorithm is as follows:

* Start at the root node
* Recursively call the pre-order function on the subtree to the left of the current node
* Recursively call the pre-order function on the subtree to the right of the current node
* Check the value of the current node; if it has a value, record it

![Post](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Sorted_binary_tree_postorder.svg)

In the above example, starting at the root node, we would capture the values in this order: A, C, E, D, B, H, I, G, F.

We can see that the implementation of these three kinds of DFS are very similar. The pseudocode is the same, just in a different order! Indeed, once you implement one of these algorithms, you can implement the rest just by changing the order of code!

#### Breadth First Search

The other alternative to traversing is to search horizontally, or through the "breadth" of the tree. The algorithm is as follows:

* start at the root
* place the root node in a queue
* while there is anything in the queue
  * remove the first element in the queue (dequeue)
    * if what has been dequeued has a left node
      * enqueue the left node
    * if what has been dequeued has a right node
      * enqueue the right node

![](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Sorted_binary_tree_breadth-first_traversal.svg)

In the above example, starting at the root node, we would capture the values in this order: F, B, G, A, D, I, C, E, H.

## Binary Search Trees - Removal

### Removing a node in a binary search tree
We've talked about a fair amount of functionality that we could implement on binary search trees. The biggest feature we haven't talked about yet is also one the most complex: removing a node. Let's examine the three situations in which a node is removed in increasing difficulty.

#### Removing a node with no children
The simplest possible scenario is that the node we want to remove has no children. In this case, all we need to do is ensure that the parent node of the node to be removed (if the node to be removed is not the root) is aware that the node has been removed.

#### Removing a node with one child
If we remove a node that has one child, we need to make sure to update the parent of the removed node and set its left or right property to be the single child of the removed node.

#### Removing a node with two children
Removing a node with two children is a bit more difficult, because after removal the tree still needs to satisfy the conditions of a binary search tree. Here are the steps involved:

* Find the node to remove
* Find the successor of the node
* Replace the node to be deleted with the **successor**

What is the **successor**? The leftmost child of the right child, if your current node has a right child. If the right child has no left child, the right child is your in-order successor. In other words, the successor is the unique node which can replace the node being removed and keep the subtree below the node being removed as a binary search tree.

## Binary Heaps

### Introduction

In addition to binary search trees, there is a similar data structure called a binary heap which shares some characteristics to binary search trees, but is a bit different in its implementation, which makes it a better data structure for some operations, but not others. With binary heaps, there are two common implementations, a max heap (the higher nodes bubble up to the root) and a min heap (the lower nodes bubble up to the root)

A binary heap can be implemented in two different ways, either as a tree or as an array, but let's first define the rules for a binary heap.

* each node can only have at most two children (similar to a binary search tree)
* when a node is added, you always start at the root and then keep adding, top to bottom, left to right. This is unlike a binary search tree. In a binary search tree the spot where you add a node depends on the value, but in a binary heap, the spot in which you add is always in order from top to bottom, left to right. Let's take a look at a one kind of binary heap - a max heap

### Max Heaps
Let's take a look at a max-heap:

![Max Heap](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Max-Heap.svg)

Notice that the larger values are closer to the root, with the largest value being the root. Remember the order of a heap, everything must be from top to bottom and then left to right so all that matters in terms of the max value is that the parent node is always greater than the child node. This is not like a binary search tree where all values less than a parent node go on the left. With a binary heap we build the data structure starting from the top and going to the bottom and then left to right. If another node were to be inserted, it would be to the left of the node with a values of 3.

### Min Heaps

Let's take a look at a min-heap:

![Min Heap](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Min-heap.png)

Notice that the smaller values are closer to the root, with the smallest value being the root. If another node were to be inserted, it would be to the left of `19`

### Insertion

Let's now take a look at how to insert a node into a binary heap. For this example we will be using a max heap. Let's first examine the operations necessary for correctly inserting a node in a max-heap.

1. Add the element to the heap (work your way from top to bottom, then left to right). We do not worry about comparing values and trying to insert it at the correct position based on its value, we only need to place it in the correct spot to satisfy the rules of a heap (nodes are placed top to bottom, then left to right).
1. Once the element is placed at the last spot in the heap (top to bottom, left to right), compare the element with its parent. If the element is less than its parent, it is in the correct order and you are done. If the element is greater than its parent, you swap the placement of the parent node and the element. Keep repeating this process until the element you are adding has a parent that is greater than itself or the element you are adding is at the root. This can be done iteratively or recursively.

### Deletion

Let's now take a look at how to remove a node into a binary heap. For this example we will be using a max heap. While we could remove nodes from anywhere in a heap, removal is commonly done through removing the root node (the highest value in a max heap or the lowest value in a min heap). Here is how it works with a max-heap:

Replace the root of the heap with the last element on the last level (all the way on the bottom, the last node remaining going from left to right). Once again, we are not worried about comparing values, we just need to move another node to where the root node was (since it is now removed). We will compare values later.
Compare the new root node with its children, if it is greater than both of its children, keep it there. If it is less than its children, pick the higher of the children and swap the position of the new root with the child. Keep repeating this process until the node which has become the root is in the correct place (has a parent with a greater value).

### Array implementation
So far we have seen how to visualize a binary heap using a tree, but we can also implement it with an array. Arrays are how binary heaps are commonly implemented in JavaScript for common use cases like heapsort and priority queues. When we build a heap using an array, it is important to understand the placement of parents relative to their children. Here is the rule with regards to that:

For a parent at index n:
- its left child will be at index 2n + 1
- its right child will be at index 2n + 2

For a child node at index n
- its parent node will be at index Math.floor( (n-1) / 2 )

Here is what a min-heap with an array representation would look like:

![](https://github.com/PetarShopov/Knowledge/blob/master/screenshots/Binary_Heap_with_Array_Implementation.jfif)

Using the index values in the array, see how the 2n+1 and 2n+2 rules apply as well as finding a parent index from a child index. These rules are essential to understand for inserting and deleting when using an array to represent a binary heap.

### Use Cases
Binary Heaps are commonly used for the following (as well as quite a few other things):

**heapsort** - Heapsort is a useful in-place (O(1) space complexity) sorting algorithm that has an average performance of O(n log(n)). It requires building a heap and then swapping values to sort.

**priority queue** - We previously have seen queues which allow for O(1) insertion and deletion and a more advanced implementation of a queue is one that can re-order itself when a new element is enqueued. The elements in the queue are re-ordered in terms of their priority, which is why this is called a priority queue. Priority queues are easily implemented using min or max heaps to manage the priority and ordering of the queue.

**min-max-heap** - we have seen min and max heaps, but there is also another data structure called a min-max heap which is a combination of min and max heaps and are frequently used to implement double-ended priority queues.

Performance Characteristics
Binary heaps have impressive performance characteristics for deletion and insertion, but they are not as efficient as binary search trees for searching since each node must be visited. The space complexity for a binary heap is O(n) similar to binary search trees.
```
Operation	Average Runtime
search	                O(n)
insert	                O(1)
delete	                O(log(n))
space complexity	O(n)
```