For each definition phrase we choose the best Cyc term. They are not checked against disjointedness.

Disambiguation of definition mapping is similar to category mapping. We count support values for each Cyc term candidate. The support is number of generalizations to and from Cyc term candidates for:
* categories of articles
* Wikipedia disambiguation in parentheses in article name (not implemented yet)
* higher categories (not implemented)

| Articles | Count | 
| --- | ---: |
| One candidate with support | 1 255 502 |
| More candidates with support, one with highest value | 58 231 |
| One candidate without support | 1 172 434 |
| More candidates with support, more with highest value | 225 548 |
| More candidates, all without support | 790 217 |

Among "More candidates, all without support" are 111 776 articles with parentheses in name.


## WoLE

### Types 1 (one candidate with support)

Coverage: 359/933 38.5%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.982 | 0.984 | 0.966 |
| Recall | 0.249 | 0.850 | 0.722 |
| F1 | 0.397 | 0.912 | 0.826 |
| Article-wise precision | 0.982 | 0.981 | 0.966 |
| Article-wise recall | 0.250 | 0.841 | 0.737 |
| Article-wise F1 | 0.399 | 0.906 | 0.836 |

### Types 2 (more candidates with support, one with highest value)

Coverage: 410/933 43.9%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.968 | 0.979 | 0.954 |
| Recall | 0.233 | 0.861 | 0.729 |
| F1 | 0.375 | 0.917 | 0.827 |
| Article-wise precision | 0.968 | 0.976 | 0.953 |
| Article-wise recall | 0.234 | 0.861 | 0.753 |
| Article-wise F1 | 0.377 | 0.915 | 0.841 |

### Types (4) - default

Coverage: 603/933 64.6%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.928 | 0.949 | 0.915 |
| Recall | 0.308 | 0.783 | 0.676 |
| F1 | 0.462 | 0.858 | 0.778 |
| Article-wise precision | 0.928 | 0.948 | 0.921 |
| Article-wise recall | 0.312 | 0.800 | 0.716 |
| Article-wise F1 | 0.467 | 0.867 | 0.806 |

### Types - res

Coverage: 603/933 64.6%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.928 | 0.952 | 0.921 |
| Recall | 0.308 | 0.807 | 0.712 |
| F1 | 0.462 | 0.874 | 0.803 |
| Article-wise precision | 0.928 | 0.948 | 0.921 |
| Article-wise recall | 0.312 | 0.801 | 0.720 |
| Article-wise F1 | 0.467 | 0.868 | 0.808 |

### GS + types

Coverage: 901/933 96.6%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.716 | 0.859 | 0.806 |
| Recall | 0.673 | 0.646 | 0.554 |
| F1 | 0.694 | 0.738 | 0.657 |
| Article-wise precision | 0.725 | 0.735 | 0.717 |
| Article-wise recall | 0.672 | 0.606 | 0.556 |
| Article-wise F1 | 0.698 | 0.664 | 0.626 |

### GS + types - res

Coverage: 895/933 95.9%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.832 | 0.888 | 0.814 |
| Recall | 0.634 | 0.812 | 0.705 |
| F1 | 0.719 | 0.849 | 0.755 |
| Article-wise precision | 0.836 | 0.841 | 0.830 |
| Article-wise recall | 0.633 | 0.806 | 0.796 |
| Article-wise F1 | 0.720 | 0.823 | 0.812 |

### Db + tp

Coverage: 705/933 75.6%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.932 | 0.954 | 0.919 |
| Recall | 0.311 | 0.729 | 0.597 |
| F1 | 0.467 | 0.826 | 0.724 |
| Article-wise precision | 0.932 | 0.944 | 0.919 |
| Article-wise recall | 0.314 | 0.747 | 0.660 |
| Article-wise F1 | 0.470 | 0.834 | 0.768 |

### Db + tp - res

Coverage: 704/933 75.5%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.931 | 0.957 | 0.924 |
| Recall | 0.305 | 0.796 | 0.684 |
| F1 | 0.459 | 0.869 | 0.786 |
| Article-wise precision | 0.931 | 0.947 | 0.924 |
| Article-wise recall | 0.307 | 0.788 | 0.717 |
| Article-wise F1 | 0.462 | 0.860 | 0.807 |

## Tipalo

### Types

Coverage: 44/99 44.4%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.041 | 0.933 | 0.400 |
| F1 | 0.078 | 0.966 | 0.571 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.041 | 0.921 | 0.400 |
| Article-wise F1 | 0.078 | 0.959 | 0.571 |