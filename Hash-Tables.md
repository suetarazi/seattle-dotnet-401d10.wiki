https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/Hashtables.html

Terminology (taken from article):

1. Hash - A hash is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose. In the case of a hashtable, it is used to determine the index of the array.
1. Buckets - A bucket is what is contained in each index of the array of the hashtable. Each index is a bucket. An index could potentially contain multiple key/value pairs if a collision occurs.
1. Collisions - A collision is what happens when more than one key gets hashed to the same location of the hashtable.

* a hash map uses a “hash function” to place each item at a precise index location, based off it’s key.
* the hash function takes a key and returns an integer. We use the integer to determine where the key/value pair should be placed in the array. It is therefore O(1).
* hash code is used again to read something from the hash map using the key and returning the item at that key.

Solving Collisions:
* Collisions are solved by changing the initial state of the buckets. Instead of starting them all as null we can initialize a LinkedList in each one! Now if two keys resolve to the same index in the array then their key/value pairs can be stored as a node in a linked list. 

4 Steps to Storing a Value in A Hash:
1. accept a key
1. calculate the hash of the key
1. use modulus to convert the hash into an array index
1. store the key with the value by appending both to the end of a linked list

5 Steps to Retrieving a Value from a Hash:
1. accept a key
1. calculate the hash of the key
1. use modulus to convert the hash into an array index
1. use the array index to access the short LinkedList representing a bucket
1. search through the bucket looking for a node with a key/value pair that matches the key you were given

Useful Internal Methods:

### Add()
When adding a new key/value pair to a hashtable:

1. send the key to the GetHash method.
1. Once you determine the index of where it should be placed, go to that index
1. Check if something exists at that index already, if it doesn’t, add it with the key/value pair.
1. If something does exist, add the new key/value pair to the data structure within that bucket.

### Find()
1. The Find takes in a key, gets the Hash, and goes to the index location specified. Once at the index location is found in the array, it is then the responsibility of the algorithm the iterate through the bucket and see if the key exists and return the value.

### Contains()
1. The Contains method will accept a key, and return a bool on if that key exists inside the hashtable. The best way to do this is to have the contains call the GetHash and check the hashtable if the key exists in the table given the index returned.

### GetHash()
1. The GetHash will accept a key as a string, conduct the hash, and then return the index of the array where the key/value should be placed.

https://www.youtube.com/watch?v=MfhjkfocRR0
* A good youtube video about Hash Tables

https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/
* A tutorial about Hash Tables