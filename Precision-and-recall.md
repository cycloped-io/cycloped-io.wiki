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

# June 2013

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
| `cp_res` | 98.6 |  63.4 |  77.2 |
| `gs_res` | 87.4 |  57.5 |  69.4 |
| `db`     | 96.9 |  35.2 |  51.7 |
| `db+cp_res` | **98.8** |  69.5 |  81.6 |
| `cp+gs_res` | 90.8 |  70.0 |  79.0 |
| `gs+db_res` | 88.1 |  66.1 |  75.6 |
| `db+cp+gs_res` | 93.1 |  **76.0** |  **83.7** |

## Detailed results for WoLE dataset

### Compound categories `cp_all_0.5_res`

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


### Global support with conflict resolution `gs_res`

Coverage: 865/930 93.0%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.890 |      0.919 |       0.871 |
| Recall                    |   0.617 |      0.801 |       0.706 |
| F1                        |   0.729 |      0.856 |       0.780 |
| Article-wise precision    |   0.892 |      0.891 |       0.883 |
| Article-wise recall       |   0.614 |      0.796 |       0.786 |
| Article-wise F1           |   0.727 |      0.841 |       0.832 |

### DBpedia `db`

Coverage: 435/930 46.8%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   1.000 |      1.000 |       1.000 |
| Recall                    |   0.102 |      0.602 |       0.411 |
| F1                        |   0.185 |      0.751 |       0.583 |
| Article-wise precision    |   1.000 |      1.000 |       1.000 |
| Article-wise recall       |   0.104 |      0.613 |       0.423 |
| Article-wise F1           |   0.188 |      0.760 |       0.594 |


### DBpedia + compound categories with conflict resolution `db+cp_all_0.5_res`

Coverage: 678/930 72.9%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.970 |      0.980 |       0.970 |
| Recall                    |   0.368 |      0.753 |       0.660 |
| F1                        |   0.534 |      0.852 |       0.785 |
| Article-wise precision    |   0.970 |      0.971 |       0.970 |
| Article-wise recall       |   0.369 |      0.711 |       0.697 |
| Article-wise F1           |   0.534 |      0.821 |       0.811 |

### Compound categories and global support with conflict resolution `cp_all_0.5+gs_res`

Coverage: 877/930 94.3%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.899 |      0.926 |       0.881 |
| Recall                    |   0.615 |      0.790 |       0.689 |
| F1                        |   0.731 |      0.852 |       0.773 |
| Article-wise precision    |   0.901 |      0.899 |       0.893 |
| Article-wise recall       |   0.612 |      0.782 |       0.773 |
| Article-wise F1           |   0.729 |      0.836 |       0.828 |


### DBpedia + global support with conflict resolution `gs+db_res`

Coverage: 869/930 93.4%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.901 |      0.932 |       0.887 |
| Recall                    |   0.626 |      0.804 |       0.701 |
| F1                        |   0.739 |      0.863 |       0.783 |
| Article-wise precision    |   0.901 |      0.900 |       0.893 |
| Article-wise recall       |   0.624 |      0.798 |       0.789 |
| Article-wise F1           |   0.737 |      0.846 |       0.838 |


### DBpedia + compound categories + global support with conflict resolution `db+cp_all_0.5+gs_res`

Coverage: 881/930 94.7%

|                           | Neutral | Permissive | Restrictive |
| ------------------------- | ------- | ---------- | ----------- |
| Precision                 |   0.907 |      0.936 |       0.890 |
| Recall                    |   0.602 |      0.777 |       0.661 |
| F1                        |   0.724 |      0.849 |       0.759 |
| Article-wise precision    |   0.910 |      0.907 |       0.902 |
| Article-wise recall       |   0.599 |      0.758 |       0.750 |
| Article-wise F1           |   0.723 |      0.826 |       0.819 |



# May 2013

## DBpedia

### infobox most specified

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.966 | 0.968 | 0.933 |
| Recall | 0.101 | 0.583 | 0.394 |
| F1 | 0.182 | **0.727** | 0.554 |
| Article-wise precision | 0.966 | 0.968 | 0.933 |
| Article-wise recall | 0.102 | 0.594 | 0.406 |
| Article-wise F1 | 0.184 | 0.736 | 0.566 |

#### only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.963 | 0.967 | 0.929 |
| Recall | 0.100 | 0.682 | 0.491 |
| F1 | 0.182 | **0.800** | 0.642 |
| Article-wise precision | 0.963 | 0.967 | 0.929 |
| Article-wise recall | 0.101 | 0.682 | 0.491 |
| Article-wise F1 | 0.182 | 0.800 | 0.642 |

### heuristic most specified

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | NaN | 1.000 | NaN |
| Recall | 0.000 | 0.074 | 0.000 |
| F1 | NaN | **0.138** | NaN |
| Article-wise precision | 0.000 | 1.000 | 0.000 |
| Article-wise recall | 0.000 | 0.077 | 0.000 |
| Article-wise F1 | 0.000 | 0.143 | 0.000 |

#### only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | NaN | 1.000 | NaN |
| Recall | 0.000 | 0.125 | 0.000 |
| F1 | NaN | **0.222** | NaN |
| Article-wise precision | 0.000 | 1.000 | 0.000 |
| Article-wise recall | 0.000 | 0.125 | 0.000 |
| Article-wise F1 | 0.000 | 0.222 | 0.000 |

## Local support

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.717 | 0.852 | 0.799 |
| Recall | 0.630 | 0.630 | 0.541 |
| F1 | 0.671 | **0.724** | 0.645 |
| Article-wise precision | 0.726 | 0.737 | 0.716 |
| Article-wise recall | 0.627 | 0.584 | 0.532 |
| Article-wise F1 | 0.673 | 0.651 | 0.610 |

### with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.835 | 0.888 | 0.819 |
| Recall | 0.591 | 0.788 | 0.682 |
| F1 | 0.692 | **0.835** | 0.744 |
| Article-wise precision | 0.839 | 0.845 | 0.831 |
| Article-wise recall | 0.589 | 0.778 | 0.764 |
| Article-wise F1 | 0.692 | 0.810 | 0.796 |

## Global support

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.716 | 0.850 | 0.798 |
| Recall | 0.634 | 0.630 | 0.541 |
| F1 | 0.672 | **0.724** | 0.645 |
| Article-wise precision | 0.723 | 0.734 | 0.714 |
| Article-wise recall | 0.631 | 0.584 | 0.534 |
| Article-wise F1 | 0.674 | 0.651 | 0.611 |

### with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.837 | 0.887 | 0.819 |
| Recall | 0.597 | 0.791 | 0.685 |
| F1 | 0.697 | **0.836** | 0.746 |
| Article-wise precision | 0.841 | 0.846 | 0.832 |
| Article-wise recall | 0.595 | 0.783 | 0.770 |
| Article-wise F1 | 0.697 | 0.813 | 0.800 |

## Global support semantic

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.699 | 0.774 | 0.687 |
| Recall | 0.503 | 0.417 | 0.314 |
| F1 | 0.585 | **0.542** | 0.431 |
| Article-wise precision | 0.710 | 0.727 | 0.701 |
| Article-wise recall | 0.507 | 0.457 | 0.405 |
| Article-wise F1 | 0.592 | 0.561 | 0.514 |

### with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.849 | 0.889 | 0.836 |
| Recall | 0.457 | 0.678 | 0.572 |
| F1 | 0.594 | **0.770** | 0.679 |
| Article-wise precision | 0.855 | 0.860 | 0.846 |
| Article-wise recall | 0.462 | 0.661 | 0.638 |
| Article-wise F1 | 0.600 | 0.748 | 0.728 |

## Merged

### Global support & DBpedia infobox most specified

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.722 | 0.855 | 0.801 |
| Recall | 0.651 | 0.627 | 0.535 |
| F1 | 0.684 | **0.724** | 0.641 |
| Article-wise precision | 0.730 | 0.738 | 0.720 |
| Article-wise recall | 0.649 | 0.570 | 0.521 |
| Article-wise F1 | 0.687 | 0.643 | 0.605 |

#### with resolved conflicts

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.848 | 0.901 | 0.835 |
| Recall | 0.607 | 0.794 | 0.680 |
| F1 | 0.707 | **0.844** | 0.750 |
| Article-wise precision | 0.851 | 0.855 | 0.843 |
| Article-wise recall | 0.606 | 0.785 | 0.773 |
| Article-wise F1 | 0.708 | 0.818 | 0.807 |

### Global support & DBpedia infobox most specified & DBpedia heuristic most specified

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.722 | 0.855 | 0.801 |
| Recall | 0.648 | 0.620 | 0.527 |
| F1 | 0.683 | 0.719 | 0.635 |
| Article-wise precision | 0.730 | 0.738 | 0.720 |
| Article-wise recall | 0.646 | 0.559 | 0.510 |
| Article-wise F1 | 0.685 | 0.636 | 0.597 |

#### with resolved conflicts

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.852 | 0.904 | 0.838 |
| Recall | 0.600 | 0.780 | 0.660 |
| F1 | 0.704 | **0.837** | 0.739 |
| Article-wise precision | 0.855 | 0.859 | 0.847 |
| Article-wise recall | 0.599 | 0.771 | 0.759 |
| Article-wise F1 | 0.705 | 0.812 | 0.801 |

### Global support & DBpedia infobox most specified only FirstOrderCollections - resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.849 | 0.900 | 0.833 |
| Recall | 0.610 | 0.801 | 0.691 |
| F1 | 0.710 | **0.848** | 0.755 |
| Article-wise precision | 0.851 | 0.855 | 0.843 |
| Article-wise recall | 0.609 | 0.789 | 0.778 |
| Article-wise F1 | 0.710 | 0.821 | 0.809 |

### Global support resolved & DBpedia infobox most specified only FirstOrderCollections - resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.840 | 0.892 | 0.822 |
| Recall | 0.610 | 0.795 | 0.685 |
| F1 | 0.707 | **0.841** | 0.747 |
| Article-wise precision | 0.844 | 0.848 | 0.836 |
| Article-wise recall | 0.609 | 0.783 | 0.772 |
| Article-wise F1 | 0.707 | 0.814 | 0.803 |

### Global support semantic & DBpedia most specified

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.697 | 0.785 | 0.693 |
| Recall | 0.517 | 0.435 | 0.322 |
| F1 | 0.593 | **0.560** | 0.440 |
| Article-wise precision | 0.708 | 0.722 | 0.699 |
| Article-wise recall | 0.520 | 0.460 | 0.407 |
| Article-wise F1 | 0.600 | 0.562 | 0.514 |

### Global support semantic & DBpedia most specified - resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.861 | 0.903 | 0.849 |
| Recall | 0.472 | 0.713 | 0.600 |
| F1 | 0.609 | **0.796** | 0.703 |
| Article-wise precision | 0.863 | 0.867 | 0.855 |
| Article-wise recall | 0.475 | 0.694 | 0.675 |
| Article-wise F1 | 0.613 | 0.771 | 0.755 |

## Old mapping

### Categories

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.721 | 0.765 | 0.714 |
| Recall | 0.465 | 0.575 | 0.510 |
| F1 | 0.565 | **0.656** | 0.595 |
| Article-wise precision | 0.727 | 0.764 | 0.727 |
| Article-wise recall | 0.468 | 0.571 | 0.523 |
| Article-wise F1 | 0.569 | 0.653 | 0.608 |

### Introductory sentence (definition)

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.948 | 0.931 | 0.924 |
| Recall | 0.575 | 0.931 | 0.924 |
| F1 | 0.716 | **0.931** | 0.924 |
| Article-wise precision | 0.948 | 0.930 | 0.924 |
| Article-wise recall | 0.575 | 0.946 | 0.941 |
| Article-wise F1 | 0.716 | 0.938 | 0.932 |

### Direct mapping

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.880 | 0.926 | 0.871 |
| Recall | 0.445 | 0.955 | 0.920 |
| F1 | 0.591 | **0.940** | 0.895 |
| Article-wise precision | 0.885 | 0.907 | 0.875 |
| Article-wise recall | 0.444 | 0.950 | 0.935 |
| Article-wise F1 | 0.592 | 0.928 | 0.904 |

### Infobox

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.804 | 0.902 | 0.804 |
| Recall | 0.512 | 0.894 | 0.788 |
| F1 | 0.626 | **0.898** | 0.796 |
| Article-wise precision | 0.812 | 0.878 | 0.812 |
| Article-wise recall | 0.507 | 0.932 | 0.902 |
| Article-wise F1 | 0.624 | 0.904 | 0.855 |

# Tipalo

## DBpedia most specified

Coverage: 36/99 36.4%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.028 | 0.969 | 0.500 |
| F1 | 0.054 | 0.984 | 0.667 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.028 | 0.969 | 0.500 |
| Article-wise F1 | 0.054 | 0.984 | 0.667 |

## Global support

Coverage: 69/99 69.7%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.246 | 0.734 | 0.312 |
| F1 | 0.395 | 0.847 | 0.476 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.246 | 0.702 | 0.239 |
| Article-wise F1 | 0.395 | 0.825 | 0.386 |

### with conflicts resolved

Coverage: 69/99 69.7%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.217 | 0.864 | 0.517 |
| F1 | 0.357 | 0.927 | 0.682 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.217 | 0.810 | 0.556 |
| Article-wise F1 | 0.357 | 0.895 | 0.714 |

## Merged

### DBpedia most specified & global support

Coverage: 80/99 80.8%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.212 | 0.766 | 0.317 |
| F1 | 0.351 | 0.867 | 0.481 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.212 | 0.755 | 0.235 |
| Article-wise F1 | 0.351 | 0.860 | 0.381 |

### with conflicts resolved

Coverage: 79/99 79.8%

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 1.000 | 1.000 | 1.000 |
| Recall | 0.190 | 0.873 | 0.500 |
| F1 | 0.319 | 0.932 | 0.667 |
| Article-wise precision | 1.000 | 1.000 | 1.000 |
| Article-wise recall | 0.190 | 0.814 | 0.536 |
| Article-wise F1 | 0.319 | 0.898 | 0.698 |