# Set Analysis Laboratory

## Core goal
Students must implement a set abstraction over integer values and reason carefully about correctness and complexity.

## Required operations
Students should implement and analyze:

- `insert(value)`
- `contains(value)`
- `erase(value)`
- `clear()`
- `size()`
- `empty()`
- `toVector()`
- `equals(other)`
- `isSubsetOf(other)`
- `unionWith(other)`
- `intersectionWith(other)`
- `difference(other)`

O(n) averade and worst case for insert(), contains(), erase(), clear()
O(1) average and worst case for empty() and size()
O(n log n) average and worst case for toVector()
O(n x m) average and worst case for equals(), isSubsetOf(), intersectionWith(), difference()
O((n x m)^2) average and worst for unionWith()

## Analysis expectations
Students should explain:

- average and worst-case complexity of insert, contains, erase, and union operations;
O(n) averade and worst case for insert(), contains(), erase(), clear()
O(1) average and worst case for empty() and size()
O(n log n) average and worst case for toVector()
O(n x m) average and worst case for equals(), isSubsetOf(), intersectionWith(), difference()
O((n x m)^2) average and worst for unionWith()

- why duplicate prevention matters for set semantics;
a set can't have duplicates, each integer can only be represented once
- the difference between a set and a multiset;
a multiset allow storage of duplicate elements while a set doesn't
- the cost of sorting a set’s contents when returning a vector;
O(n log n)
- the trade-offs between array-backed and tree-backed sets;
Tree's require more memory but insertion, deletion, and searching can be O(log n)
Arrays take less memory but to get O(log n) search, deletion, and insertion you need to implement binary search.
- how hashing or balancing affects performance in practical implementations.
Hash based sets have O(1) average for insetion, lookup, and deletion
Balanced tree's give O(log n) but the average is more likely (more stable cost)
## Big-O focus
Students should discuss:

- insertion cost
- membership testing cost
- deletion cost
- set equality and subset testing
- union and intersection costs for two sets of size $n$ and $m$
- total cost of converting a set to a sorted 

## Short writing prompt
In a brief paragraph, explain when a set is preferable to a vector or list, and describe how a hash-based set differs from a balanced-tree set in both performance and guarantees.

A set would be preferable compared to a vector or a list when you don't have to store multiple of the same elements (duplicates). A set automatically checks for a duplicate so it's good to store unique values. A hash based set is useful when needing O(1) search, deletion, and insertion but doesn't have to be sorted in order, so it has a o(n) worst case. A balanced tree implementation offer O(log n) search, deletion, and insertion and keeps it in sorted order. The Hash provides quick average speed but o(n) worst case, and the balanced tree is sorted and has a balanced/stable speed O(log n).
