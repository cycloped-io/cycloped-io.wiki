Legend:

* `ls` - category mapping with local support
* `gs` - category mapping with global support
* `gh` - category mapping with global heuristic
* `cp` - compound category mapping, with entropy set to 0.5
* `db` - DBpedia infobox mapping
* `_res` - conflict resolution run for the aggregated results

Datasets:

* **WoLE** - Web of Linked Entities paper, ~900 entries with positive and negative decisions,
  multiple types allowed
* **Tipalo** - ISWC 2012 paper, 99 entries, only positive, single type

# June 2014

## Aggregated results for WoLE dataset


| Method | F1 neutral | F1 permissive | F1 restrictive |
|--------|-----------:|--------------:|---------------:|
| `cp_res` | 0.536      | 0.877         | 0.836          |
| `gs_res` | 0.729 |	0.856 | 	0.780 |
| `db`     | 0.185 |	0.751 |	        0.583 |
| `db+cp_res` | 0.534 |	0.852 | 	**0.785** |
| `cp+gs_res` | 0.731 | 	0.852 | 	0.773 |
| `gs+db_res` | **0.739** | 	**0.863** | 	0.783 |
| `db+cp+gs_res` | 0.724 | 0.849 |        0.759 |

## Aggregated results for Tipalo dataset

| Methods  | Precision | Recall | F1 |
|----------|----------:|-------:|---:|
| original | 68.0      | 66.0   | 67.0 |
| `cp_res` | 98.6 |  63.4 |  77.2 |
| `gs_res` | 87.4 |  57.5 |  69.4 |
| `db`     | 96.9 |  35.2 |  51.7 |
| `db+cp_res` | **98.8** |  69.5 |  81.6 |
| `cp+gs_res` | 90.8 |  70.0 |  79.0 |
| `gs+db_res` | 88.1 |  66.1 |  75.6 |
| `db+cp+gs_res` | 93.1 |  **76.0** |  **83.7** |

## Detailed results for WoLE dataset

### `cp_res`

Maximum entropy: 0.5
Minimum support: 1

Coverage: 635/930 68.3%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.955 |      0.968 |       0.955 |
| Recall                    |   0.372 |      0.802 |       0.743 |
| F1                        |   0.536 |      0.877 |       0.836 |
| Article-wise precision    |   0.955 |      0.959 |       0.955 |
| Article-wise recall       |   0.371 |      0.784 |       0.769 |
| Article-wise F1           |   0.535 |      0.862 |       0.852 |


### `gs_res`

Coverage: 865/930 93.0%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.890 |      0.919 |       0.871 |
| Recall                    |   0.617 |      0.801 |       0.706 |
| F1                        |   0.729 |      0.856 |       0.780 |
| Article-wise precision    |   0.892 |      0.891 |       0.883 |
| Article-wise recall       |   0.614 |      0.796 |       0.786 |
| Article-wise F1           |   0.727 |      0.841 |       0.832 |

### `db`

Coverage: 435/930 46.8%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   1.000 |      1.000 |       1.000 |
| Recall                    |   0.102 |      0.602 |       0.411 |
| F1                        |   0.185 |      0.751 |       0.583 |
| Article-wise precision    |   1.000 |      1.000 |       1.000 |
| Article-wise recall       |   0.104 |      0.613 |       0.423 |
| Article-wise F1           |   0.188 |      0.760 |       0.594 |


### `db+cp_res`

Coverage: 678/930 72.9%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.970 |      0.980 |       0.970 |
| Recall                    |   0.368 |      0.753 |       0.660 |
| F1                        |   0.534 |      0.852 |       0.785 |
| Article-wise precision    |   0.970 |      0.971 |       0.970 |
| Article-wise recall       |   0.369 |      0.711 |       0.697 |
| Article-wise F1           |   0.534 |      0.821 |       0.811 |

###  `cp+gs_res`

Coverage: 877/930 94.3%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.899 |      0.926 |       0.881 |
| Recall                    |   0.615 |      0.790 |       0.689 |
| F1                        |   0.731 |      0.852 |       0.773 |
| Article-wise precision    |   0.901 |      0.899 |       0.893 |
| Article-wise recall       |   0.612 |      0.782 |       0.773 |
| Article-wise F1           |   0.729 |      0.836 |       0.828 |


### `gs+db_res`

Coverage: 869/930 93.4%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.901 |      0.932 |       0.887 |
| Recall                    |   0.626 |      0.804 |       0.701 |
| F1                        |   0.739 |      0.863 |       0.783 |
| Article-wise precision    |   0.901 |      0.900 |       0.893 |
| Article-wise recall       |   0.624 |      0.798 |       0.789 |
| Article-wise F1           |   0.737 |      0.846 |       0.838 |


### `db+cp+gs_res`

Coverage: 881/930 94.7%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.907 |      0.936 |       0.890 |
| Recall                    |   0.602 |      0.777 |       0.661 |
| F1                        |   0.724 |      0.849 |       0.759 |
| Article-wise precision    |   0.910 |      0.907 |       0.902 |
| Article-wise recall       |   0.599 |      0.758 |       0.750 |
| Article-wise F1           |   0.723 |      0.826 |       0.819 |