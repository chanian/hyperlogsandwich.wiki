# HyperLogSandwich
A composite probabilistic data structure for cardinality estimation on frequency based subsets of multisets.

## Application
This aims to solve the general counting problem for the question:
**Given multiset A, how many items have appeared n or more times in A?**

Real world examples:
* How many people viewed 4 or more of my Tweets this month?
* How many users watched this video 2 times this week?
* How many users visited this website 3 times during an arbitrary time range?
* How many log exceptions happened 10+ times last week?
* How many people listened to any of these songs two or more times?

## Requirements / Desires
* more space efficient than naive counting
* support associative binary union operation

## Approach
To achieve the desired requirements above I explored two approaches. Both approaches rely on the probabilistic cardinality estimation provided HyperLogLogs, and sandwiching these datastructures between other probabilistic datastructures. First approach assembles a LinkedList, with Bloomfilters at each node, sandwiching individual HyperLogLog's along each node. The second approach uses a CountMinSketch's frequency estimations as indices into a table of HyperLogLogs.
