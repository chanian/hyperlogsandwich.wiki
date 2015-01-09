# HyperLogSandwich
A composite probabilistic data structure for cardinality estimation on frequency based subsets of multisets.

![Group by uuid, Count, Group by Count](https://pbs.twimg.com/media/B65jEX9CIAAB794.png)

## Application
This aims to solve the general counting problem for the question:
> **Given multiset A, how many items have appeared n or more times?**

Real world examples:
* How many people viewed 4 or more of my Tweets this month?
* How many users watched this video 2 times this week?
* How many users visited this website 3 times during an arbitrary time range?
* How many log exceptions happened 10+ times last week?
* How many people listened to any of these songs two or more times?

## Requirements / Desires
* more space efficient than naive counting
* support associative binary operation

## Approach
To achieve the desired requirements above I explored two approaches. Both approaches rely on the probabilistic cardinality estimation provided HyperLogLogs, and sandwiching these datastructures between other probabilistic datastructures. First approach assembles a LinkedList, with Bloomfilters at each node, sandwiching individual HyperLogLog's along each node. The second approach uses a CountMinSketch's frequency estimations as indices into a table of HyperLogLogs.

### HyperLogSandwich with CountMinSketch

![CountMinSketch index](https://pbs.twimg.com/media/B65mv4VCcAApKBc.png)

     depth = d
     initialize collection of d HyperLogLogs, HLL[0]..HLL[d - 1]
     initialize cms CountMinSketch
     for each item in stream:
        # the 0th HyperLogLog always gets set, avoiding over-saturated CMSs
        H[0].insert(item)

        cms.count(item, 1)
        frequency = cms.query(item)
        H[frequency - 1].insert(item)

For the given data distribution where we take 100,000 unique items with the frequency distribution as described below:
![](https://pbs.twimg.com/media/B65zW01CQAAVcj3.png)

![HyperLogSandwich: Count Min Sketch, Cardinality / Error](https://pbs.twimg.com/media/B65mKzoCUAA0oQF.png)

***

### (alternative) HyperLogSandwich with Bloomfilter

![Bloomfilter Chain](https://pbs.twimg.com/media/B65mt-jCQAEDSQP.png)

     depth = d
     initialize collection of d HyperLogLogs, HLL[0]..HLL[d - 1]
     initialize bf Bloomfilters, BF[0]..BF[d - 1]
     for each item in stream:
        for i = 0..depth-1
            h[i].set(item)
            if(!bf[i].query(item)):
                bf[i].set(item)
                break;
