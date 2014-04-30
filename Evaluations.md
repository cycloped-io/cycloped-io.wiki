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

We compare each classification that was verified by the annotators with each classification produced
by our algorithm. Two questions are considered:
* if the verification was positive: _Is the article **X** a kind of **term** ?_, e.g. 
  _Is Michael Jackson a singer?_
* if the verification was negative: _Is the article **X** not a kind of **term**?_, e.g.
  _Is Micheal Jackson not an organization?_

There might be several outcomes of such questions, depending on the **terms**:
* if they are equal then it is TP or FP (depending on decision made by the algorithm and annotator)
* if verification was positive then:
  * if mapping term generalizes to validation term then it is TP (because we can infer that the
    answer is true, e.g. algorithm decides that _Michael Jackson was a American Singer_, so
    the answer for the question _Is (was) Michael Jackson a Singer_ is **yes**)
  * if mapping and validation terms are disjoint then it is FN (because the algorithm infers
    that the answer is **no**)
  * if neither of the situations occurs, the result is discarded (not included in the statistics)
* if verification was negative then:
  * if mapping and validation terms are disjoint then it is TN (because the algorithm correctly
    infers the answer to be **no**)
  * if mapping term generalizes to validation term then it is FP (because the algorithm incorrectly
    infers the answer to be **yes**)
  * if neither of the situations occurs, the result is discarded (not included in the statistics)


### Restrictive

The schema is similar to permissive with the exception that we do not include decisions made
via generalization relation. It accommodates the fact that even if we can infer from _American singer_
_Singer_, we cannot tell that _American singer_ is in fact a valid. However if the verification
was negative, we use the generalization relation, to infer that the decision is wrong (FP).


### Example-wise Pr/Rc computation

We sum all classes (TP, TN, FP, FN) and calculate precision and recall. This can be biased by some article having a lot of categories (e.g. hundreds). 

### Article-wise Pr/Rc computation

We calculate precision and recall for every article and compute means for article-wise averaged values.