## Verification data

Data contains 1000 Wikipedia article - Cyc collection pairs and decisions if the classification is valid.
The data was collected in the previous research efforts [A. Pohl, WoLE 2012](http://ceur-ws.org/Vol-906/paper2.pdf). The decisions were provided by two annotators and were adjudicated by super-annotator
if the decisions were different.

## Precision and recall

We developed different several variants of precision and recall measures. The reason for that was the 
fact the algorithm may provide multiple classifications which could be disjoint with the set
of verified classifications. 

### Neutral

This is a standard way by strict matching of terms:
* a classification verified by annotator as valid and present in the algorithm results
  is counted as **true positive**
* a classification ver. as invalid and present in the results is counted as **false positive**
* total number of classifications verified as valid (TV) is the denominator of recall, so Rc = TP / TV
* precision is defined as Pr = TP / (TP + FP)

As a result neutral scheme doesn't provide any insight into the classifications produced by the 
algorithm but not present in the validation set.

### Permissive

We evaluate each mapping term with each verification term and ask if based on mapping term we can answer question _Is (not) the article a validation term?_:
* if they are equal then it is TP or FP (depending on decision)
* if verification term is positive then
  * if mapping term generalizes to validation term then it is TP
  * if mapping and validation terms are disjoint then it is FN
* if verification term is negative then
  * if mapping and validation terms are disjoint then it is TN
  * if mapping term generalizes to validation term then it is FP


### Restrictive

We evaluate each mapping term with each verification term and ask if based on mapping term we can answer question _Is (not) the article a validation term?_:
* if they are equal then it is TP or FP (depending on decision)
* if verification term is positive then
  * if mapping and validation terms are disjoint then it is FN
* if verification term is negative then
  * if mapping and validation terms are disjoint then it is TN

### Example-wise Pr/Rc computation

We sum all classes (TP, TN, FP, FN) and calculate precision and recall. This can be biased by some article having a lot of categories (in hundreds). 

### Article-wise Pr/Rc computation

We calculate precision and recall for every article and compute means.