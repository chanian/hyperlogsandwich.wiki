# HyperLogSandwich
A probabilistic data structure for cardinality estimation of frequency based subsets of multisets.

## Application
This aims to solve the general counting problem for the question:
**Given multiset A, how many items have appeared n or more times?**

Real world examples:
* How many users watched this video 2 times today?
* How many users visited this website 3 times during an arbitrary time range?
* How many log exceptions happened 15 times last week?
* How many people listened to song X, Y or Z, 4 times?
(all above examples assume unique occurrences is also desired)

## Requirements / Desires
* more space efficient than naive counting
* support union operation
* support associative binary operations
* support commutative binary operations

## Approach
To achieve the desired requirements above I took two approaches. First creating assembling a LinkedList with Bloomfilters at each node and sandwiching individual HyperLogLog's along each edge. The second approach uses a CountMinSketch estimations as indices into a table of HyperLogLogs. Both approaches rely on the probabilistic cardinality estimation provided HyperLogLogs, and sandwiching these datastructures between other probabilistic datastructures.
