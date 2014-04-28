## Local support

### 3rd edition of the algorithm

Differences vs (2) (check [ticket](/structureddynamics/wikipedia-umbel/issues/51) for details):
* categories with multiple heads are mapped to the generalization of the heads
* Cyc candidates for parents with multiple heads are concatenated
* 8 Wikipedia editions are consulted for evidences

|  Categories                                                 | count | percent |
|-------------------------------------------------------------|------:|--------:|
|  Total (non-administrative & plural head)                   | 616143 | 100.0%  |
|  Unambig. mapped                                            | 143961 | 23.4%  |
|  Not mapped (no name match)                                 | 46636 | 7.6%  |
|  Not disambiguated (name match, no local disambiguation)    | 411666 | 66.8%  |
|  Ambiguous (multiple results)                               | 13880 | 2.3%  |
|  With instances (instance h. was employed)                  | 30344 | 4.9%  |
|  With ambig. instances:                                     | 399 | 0.1%  |
|  Unique disamb. cyc terms:                                  | 4192 | |
|  Unique cyc terms:                                          | 9340 | |

Article coverage (number of articles that will receive at least on type based on the mapping): 

| Article type | count | % |
|--------------|-------:|---:|
| All articles | 4366636 | 100% |
| Covered articles | 3461252 | 79.3% |
| Articles excluding [special Wikipedia pages](special-wikipedia-pages-2014) | 4052085 | 92.8% |
| Covered articles (excluding special Wikipedia pages) |  (est.) 3461252 | 85.4% |
| Regular articles with at least one category with plural head | 3700010 | 84.7% |
| Covered articles (regurlar  & at lest 1 plural category) | (est.) 3461252 | 93.5% |

### 2nd edition of the algorithm

Differences vs (1) (check [ticket](/structureddynamics/wikipedia-umbel/issues/40) for details):
* select only most specific collections
* gradual decomposition of name
* incorporate Polish category taxonomy
* use eponymous links
* more plural categories (via Wikidictionary singular/plural)

|  Categories                 | count | percent |
|-----------------------------|------:|--------:|
|  Total (non-administrative & plural head)                   | 627669 | 100.0%  |
|  Unambig. mapped                                            | 133409 | 21.3%  |
|  Not mapped (no name match)                                 | 44745 | 7.1%  |
|  Not disambiguated (name match, no local disambiguation)    | 444595 | 70.8%  |
|  Ambiguous (multiple results)                               | 4920 | 0.8%  |
|  With instances (instance h. was employed)                  | 27454 | 4.4%  |
|  With ambig. instances:                                     | 111 | 0.0%  |
|  Unique disamb. cyc terms:                                  | 4013 | |
|  Unique cyc terms:                                          | 9551 | |


### 1st edition of the algorithm

Original mapping algorithm

| Categories         |  count |
|--------------------|-------:|
| Total (non-administrative & plural head)                | 583401 |
| Unambiguously  mapped                                   | 102794 |
| Not mapped (no name match)                              | 40210 |
| Not disambiguated (name match, no local disambiguation) | 392034 |
| Ambiguous (multiple results)                            | 48363 |
| With instance heuristic                                 | 26574 |
|  With ambiguous instance heuristic                      | 1135 |
| Unique disambiguated cyc terms                          |  3362 |
| All matched unique cyc terms                            |  8664 |

### Unique Cyc terms

| Cyc terms (unique)                       | Code  | count |
|------------------------------------------|-------|------:|
| Automatic mapping with successful disamb.| AD    | 3362  |
| Automatic mapping (all candidates)       | AA    | 8664  |
| Manual mapping A. Pohl                   | MA    | 2028  |
| Manual mapping Structured Dynamics       | MSD   | 1356  |
| union MA or MSD                          |       | 2619  |
| intersection AD and MA                   |       | 1417  |
| intersection AD and MSD                  |       | 805   |
| intersection AD and (MA or MSD)          |       | 1677  |
| intersection AA and MA                   |       | 1935  |
| intersection AA and MSD                  |       | 1167  |
| intersection AA and (MA or MSD)          |       | 2360  |

## Global support

### 1st edition of the algorithm

|  Categories                 | count | percent |
|-----------------------------|------:|--------:|
|  Total (non-administrative & plural head)                   | 616139 | 100.0%  |
|  Unambig. mapped                                            | 152697 | 24.8%  |
|  Not mapped (no name match)                                 | 46636 | 7.6%  |
|  Not disambiguated (name match, no local disambiguation)    | 401222 | 65.1%  |
|  Ambiguous (multiple results)                               | 15584 | 2.5%  |
|  With instances (instance h. was employed)                  | 40991 | 6.7%  |
|  With ambig. instances:                                     | 1053 | 0.2%  |
|  Unique disamb. cyc terms:                                  | 4203 | |
|  Unique cyc terms:                                          | 9342 | |

Article coverage (number of articles that will receive at least one type based on the mapping): 

| disambiguation method | count | % (total) | % (excl. lists etc.) |
|-----------------------|----------|----------:|---------------------:|
| 1-supported           | 3409903  |     79.7% | 83.3% |
| all                   | 3654219  |     83.7% | 87.4% |


Precision/recall of mapping

| disambiguation method    | precision | recall | f-measure |
|--------------------------|----------:|-------:|----------:|
| 1-supported              | 96.2%     | 68.0%  | 79.7%     |
| 1-supported, n-supported | 94.9%     | 70.5%  | 80.9%     |
| all                      | 93.7%     | 84.1%  | 88.6%     |
| all (close match)        | 98.2%     | 84.1%  | 90.6%     |