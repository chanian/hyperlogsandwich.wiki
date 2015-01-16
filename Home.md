# HyperLogSandwich
A probabilistic data structure for cardinality estimation on frequency/k-occurrence grouped subsets of multisets.

![Group by uuid, Count, Group by Count](https://pbs.twimg.com/media/B7dkDoXCcAENelU.png)
> In the figure above, we first group nodes by colour, then count each occurrence, then regroup on the frequency of those occurrences, finally counting the number of coloured nodes which appeared more than n times. Our HyperLogSandwich is an estimator on the size of each grouped bucket.

## Application
This aims to solve the general counting problem for the question:
> **Given multiset A, how many items have appeared k times?**

Unlike the HyperLogLog, which estimates the cardinality of unique items in a set, and unlike a CountMinSketch, which estimates the frequency of a specific item, the HyperLogSandwich estimates the number of unique items that have occurred for any frequency. While these exact counts could easily be computed via batch aggregation, we aim to support arbitrary composition of these structures, support for stream compute and space efficiency at the cost of low error estimation rates.

Real world examples:
* How many people viewed my Tweets 4+ times this month?
* How many users watched this video 2 times this week?
* How many users visited my website 3 times during an arbitrary time range?
* How many log exceptions happened 10+ times last week?
* How many people bought 4+ items this week?

## Requirements / Desires
* significantly more space efficient than naive counting
* support associative binary operation

## Approach
To achieve the desired requirements above I explored two approaches. Both approaches rely on the probabilistic cardinality estimation provided by the HyperLogLog[[1](http://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)], and sandwiching these data structures between other probabilistic data structures. The first approach solves the k-occurrence estimation, and the second solves the (k or more)-occurrence estimation.

### HyperLogSandwich with CountMinSketch
(k-occurrence approximation)

![CountMinSketch index](https://pbs.twimg.com/media/B7dm7zoCYAEQxa9.png)

Using the Count Min Sketch[[2](http://dimacs.rutgers.edu/~graham/pubs/papers/cm-full.pdf)] to approximate the frequency of a specific item, we then use those approximations as indices into tables of HyperLogLogs, which approximate the cardinality of unique items that had that frequency in the multiset. We can arbitrarily choose how many levels of depth/frequency we care to store by simply adding more HyperLogLogs.

     depth = d
     initialize collection of d HyperLogLogs, HLL[0]..HLL[d - 1]
     initialize cms CountMinSketch
     for each item in stream:
        # the 0th HyperLogLog always gets set, avoiding over-saturated CMSs
        H[0].insert(item)

        cms.count(item, 1)
        frequency = cms.query(item)
        H[frequency - 1].insert(item)

## Example usages:
Take n unique items - and artificially introduce duplicates with the frequency distribution as described below:
![](https://pbs.twimg.com/media/B65zW01CQAAVcj3.png)

![HyperLogSandwich: Count Min Sketch, Cardinality / Error](https://pbs.twimg.com/media/B65mKzoCUAA0oQF.png)
> Relative error vs. True Cardinality. Given this data distribution, we expect to see error increase as we start estimating larger frequencies. The probability an item has occurred with high frequency decreases given our distribution, however the probability for a mis-estimation of item frequency increases, especially as the CountMinSketch becomes saturated.

![Error/Depth](https://pbs.twimg.com/media/B659VxJCEAAcOII.png)
> Tuning the CMS and choosing a correct ε, such that 99.9% of estimations are within ε * M  from the true frequency, where M is the total stream size [[3](https://github.com/twitter/algebird/blob/develop/algebird-core/src/main/scala/com/twitter/algebird/CountMinSketch.scala#L52)]

Plotting different epsilon values for our CountMinSketch, as the likelihood of a high frequency cardinality decreases (and actual cardinality becomes smaller), our errors become much higher.

## Associative Binary Operations
This data structure is composed of a CounterMinSketch and several HyperLogLogs, which both can be represented as monoids[[4](https://github.com/twitter/algebird/blob/develop/algebird-core/src/main/scala/com/twitter/algebird/CountMinSketch.scala)][[5](https://github.com/twitter/algebird/blob/develop/algebird-core/src/main/scala/com/twitter/algebird/HyperLogLog.scala)], this data structure can also be represented as a monoid. The merge or addition operation can be achieved by merging the underlying CountMinSketch, as well as merging each individual HyperLogLog. This also means we can have differently sized/configured internal HyperLogLogs (eg: for space efficiency if we have prior knowledge of the distribution of the dataset), but still allows us to merge each HyperLogLog corresponding to each frequency estimation from the CountMinSketch.

     Define HLS1, HLS2
     Define HLS1_k as the cardinality estimation for k-occurring items
     Define HLS1.hll_i be the ith sub internal HyperLogLog
     For all i, configuration of HLS1.hll_i == HLS2.hll_i

     Then:
     Union
     |(HLS1 ∪ HLS2)_k| = |HLS1.hll_k ∪ HLS2.hll_k|

     Intersection
     |(HLS1 ∩ HLS2)_k| = |HLS1.hll_k ∪ HLS2.hll_k| - |HLS1.hll_k| - |HLS2.hll_k|

HLL Unions & Intersections (http://research.neustar.biz/2012/12/17/hll-intersections-2/)

Example1: storing a HLS per week, each storing occurrences of a specific log events. HLS1 ∪ HLS2 ∪ HLS3, combines the approximations across 3 weeks, and would let use query, for example, "how many log events occurred k times during this 3 week window?".

Example2: storing a HLS per user, each storing phone numbers called. HLS1 ∩ HLS2 ∩ HLS3, intersects approximations across 3 users, and would let use query, for example, "how many numbers did all 3 people call k times?".

***

### HyperLogSandwich with Bloomfilter
("k or more"-occurrence approximation)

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