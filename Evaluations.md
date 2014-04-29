# Verification data

Data contains 1000 Wikipedia article - Cyc collection pairs and decisions if are valid.

# Precision and recall

We developed different versions of calculating these measures.

## Neutral

This is a standard way by strict matching terms.

## Permissive

We evaluate each mapping term with each verification term and ask if based on mapping term we can answer question _Is (not) the article a validation term?_:
* if they are equal then it is TP or FP (depending on decision)
* if verification term is positive then
  * if mapping term generalizes to validation term then it is TP
  * if mapping and validation terms are disjoint then it is FN
* if verification term is negative then
  * if mapping and validation terms are disjoint then it is TN
  * if mapping term generalizes to validation term then it is FP


## Restrictive

We evaluate each mapping term with each verification term and ask if based on mapping term we can answer question _Is (not) the article a validation term?_:
* if they are equal then it is TP or FP (depending on decision)
* if verification term is positive then
  * if mapping and validation terms are disjoint then it is FN
* if verification term is negative then
  * if mapping and validation terms are disjoint then it is TN

### Example wise

We sum all classes (TP, TN, FP, FN) and calculate precision and recall. This can be biased by some article having a lot of categories (in hundreds). 

### Article wise

We calculate precision and recall for every article and compute means.