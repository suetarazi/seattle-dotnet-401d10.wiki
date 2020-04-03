https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html

# Binary Trees and Binary Search Trees
Definitions:
* Node - A node is the individual item/data that makes up the data structure
* Root - The root is the first/top Node in the tree
* Left Child - The node that is positioned to the left of a root or node
* Right Child - The node that is positioned to the right of a root or node
* Edge - The edge in a tree is the link between a parent and child node
* Leaf - A leaf is a node that does not contain any children
* Height - The height of a tree is determined by the number of edges from the root to the bottommost node

### Traversal: two types: Depth First and Breadth First. Often, recusion is used.
* Depth First: traversing the height of the tree first via: pre-order, in-order or post-order. Uses a STACK.
* Breadth First: Uses an iterative approach by going through each level of the tree node by node. Uses a QUEUE.

* Binary tree - can have up to two children per node (L and R)

* BigO
1. Inserting a new node is O(n) time.
1. Searching for a node is O(n) time.
1. Node insertion using breadth first insertion is O(w) Space, where w is the largest width of the tree.
1. Height of a tree is log n, where n is the number of nodes.
1. Searching a binary search tree is O(h) where h is the height of the tree.  BigO Space of a binary search tree is O(1) because we are not allocating additional space. 
