This approach was abandoned because of weak results. 

1. Wikipedia articles are mapped to Cyc individuals by exact name match. This set is assumed to be correct. From this point we only process articles and individuals, that have mappings.
2. For each Wikipedia category:
  1. create set _W_ of all children articles of any sub-level 
  2. for every Cyc collection
    1. create set _C_ of all individuals of any sub-level
    2. count some metric on two sets: _W_ and _C_, e.g. Jaccard index
  3. choose the best collection for this Wikipedia category basing metric

Advantages:
* do not use string matching to generate mapping candidates, e.g. category _Deaths_ maps to `Person`
  * top X collections can be used as additional candidates to main mapping method (local support)

Identified problems:
* small number of Cyc individuals
* Cyc individuals are biased towards people
* not semantic relations in Wikipedia category structure

