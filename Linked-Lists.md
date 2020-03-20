https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html

Linked List = 'is a sequence of Nodes that are connected/linked to each other. The most defining feature of a Linked List is that each Node references the next Node in the link.'
* Two types: Singly and Doubly
* Singly means there is only one reference - the NEXT node in the list
* Doubly means there link to NEXT and PREVIOUS nodes
* The HEAD is the first node in the linked list
* CURRENT is the current node being looked at

Traversal:
* Can not use foreach or for. We use NEXT until we reach a node that is NULL (results in NullReferenceException). We can do a WHILE loop and say While Node != Null;
* BigO time for Includes is O(n)
* Adding a node: Add() or NewNode.Next. Need to use AddBefore or AddAfter

Pre-Requisites:
* When making a Node class, consider requiring a value be assigned to each node so none are Null
* Require that one node gets passed in upon instantiation (this will be your Head and Current)


https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d
* [Linear vs. Non-Linear Structures](https://miro.medium.com/max/2090/1*Xokk6XOjWyIGCBujkJsCzQ.jpeg)
* Linked lists don't need to take up a single block of memory 
* Each node has two parts: data and a link to the next node


https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996
* BigO: two things to consider when thinking about how an algorithm performs i.e. Speed and Efficiency in terms of: 
1. how much time it takes at runtime 
1. how much memory it needs 




