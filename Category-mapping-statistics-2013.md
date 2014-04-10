## Automatic mapping with local heuristics (3)

Differences vs (2) (check [ticket](/structureddynamics/wikipedia-umbel/issues/51) for details):
* categories with multiple heads are mapped to generalization (with filtering)
* Cyc candidates for parents with multiple heads are concatenated
* 8 Wikipedia editions are consulted for evidences

|  Categories                 | count | percent |
|-----------------------------|------:|--------:|
|  Total (non-administrative & plural head)                   | 644489 | 100.0%  |
|  Unambig. mapped                                            | 104171 | 16.2%  |
|  Not mapped (no name match)                                 | 49025 | 7.6%  |
|  Not disambiguated (name match, no local disambiguation)    | 476551 | 73.9%  |
|  Ambiguous (multiple results)                               | 14742 | 2.3%  |
|  With instances (instance h. was employed)                  | 32964 | 5.1%  |
|  With ambig. instances:                                     | 408 | 0.1%  |
|  Unique disamb. cyc terms:                                  | 4192 | |
|  Unique cyc terms:                                          | 9340 | |

Article coverage (number of articles that will receive at least on type based on the mapping): 

| Article type | count | % |
|--------------|-------:|---:|
| All articles | 4366636 | 100% |
| Covered articles | 3461252 | 79.3% |
| Articles excluding lists, disambiguation pages, etc |  (est.) 4179926 | 95.7% |
| Covered articles (excluding lists, etc.) |  (est.) 3461252 | 82.8% |

## Automatic mapping with local heuristics (2)

Differences vs (1) (check [ticket](/structureddynamics/wikipedia-umbel/issues/40) for details):
* select only most specific collections
* gradual decomposition of name
* incorporate Polish category taxonomy
* use eponymous links
* more plural categories (via Wikidictionary singular/plural)

|  Categories                 | count | percent |
|-----------------------------|------:|--------:|
|  Total (non-administrative & plural head)                   | 627669 | 100.0%  |
|  Unambig. mapped                                            | 88664 | 14.1%  |
|  Not mapped (no name match)                                 | 44745 | 7.1%  |
|  Not disambiguated (name match, no local disambiguation)    | 489340 | 78.0%  |
|  Ambiguous (multiple results)                               | 4920 | 0.8%  |
|  With instances (instance h. was employed)                  | 27454 | 4.4%  |
|  With ambig. instances:                                     | 111 | 0.0%  |
|  Unique disamb. cyc terms:                                  | 4013 | |
|  Unique cyc terms:                                          | 9551 | |


## Automatic mapping with local heuristics (1)

Original mapping algorithm

| Categories         |  count |
|--------------------|-------:|
| Total (non-administrative & plural head)                | 583401 |
| Unambiguously  mapped                                   | 62584 |
| Not mapped (no name match)                              | 40210 |
| Not disambiguated (name match, no local disambiguation) | 432244 |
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

## Automatic mapping with global heuristics

Article coverage (number of articles that will receive at least on type based on the mapping): 

| Article type | count | % |
|--------------|-------:|---:|
| All articles | 4366636 | 100% |
| Covered articles | 3409903 | 78.1% |
| Articles excluding lists, disambiguation pages, etc |  (est.) 4179926 | 95.7% |
| Covered articles (excluding lists, etc.) | (est.) 3409903 | 81.6% |
