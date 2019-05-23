# Hash Tables

* Hashing is a technique that is used to uniquely identify a specific object from a group of similar objects. 
  * In hashing, large keys are converted into small keys by using **hash functions**. The values are then stored 
    in a data structure called **hash table**. 
* Hashing is implemented in two steps:
  1. An element is converted into an integer by using a hash function. This element can be used as an index to 
    store the original element, which falls into the hash table.
  2. The element is stored in the hash table where it can be quickly retrieved using hashed key.

     `hash = hashfunc(key)`

     `index = hash % array_size`
