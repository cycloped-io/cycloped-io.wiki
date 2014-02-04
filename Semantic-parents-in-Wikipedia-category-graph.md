# Approach

Decision, if parent relation is semantic, is made on existence genls relation between theirs noun heads.

## Algorithm:

For every relation category-parent:

1. Find possible Cyc terms for category.
2. Find possible Cyc terms for parent category.
3. If any Cyc terms for category is in relation of generalization (genls) to Cyc term for parent category, then it is semantic relation. 

# Future

Use another taxonomy, e.g. WordNet.

# Cycles

Cycles detection algorithm is trivial DFS remembering visited nodes. It is going up, by parents, because semantic children have not representation in database and need to be calculated.

1. For every globally not visited category run cycle detection procedure:
   * mark visited category as locally and globally
   * run procedure for every semantic parent with copy of locally visited categories as argument

There are 39 cycles analyzing only semantic parents.

# Removing cycles

[[Cycles in Wikipedia taxonomy]]