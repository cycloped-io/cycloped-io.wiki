## DBpedia

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.983 | 0.978 | 0.966 |
| Recall | 0.197 | 0.545 | 0.432 |
| F1 | 0.328 | 0.700 | 0.597 |
| Article-wise precision | 0.983 | 0.974 | 0.966 |
| Article-wise recall | 0.199 | 0.567 | 0.496 |
| Article-wise F1 | 0.331 | 0.717 | 0.655 |

### DBpedia (using only FirstOrderCollections)

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.982 | 0.978 | 0.965 |
| Recall | 0.190 | 0.611 | 0.495 |
| F1 | 0.318 | 0.752 | 0.655 |
| Article-wise precision | 0.982 | 0.974 | 0.965 |
| Article-wise recall | 0.192 | 0.638 | 0.567 |
| Article-wise F1 | 0.321 | 0.771 | 0.714 |

### DBpedia heuristic

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | NaN | 1.000 | NaN |
| Recall | 0.000 | 0.057 | 0.000 |
| F1 | NaN | 0.108 | NaN |
| Article-wise precision | 0.000 | 1.000 | 0.000 |
| Article-wise recall | 0.000 | 0.071 | 0.000 |
| Article-wise F1 | 0.000 | 0.133 | 0.000 |

### DBpedia most specific using only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.960 | 0.966 | 0.923 |
| Recall | 0.089 | 0.576 | 0.364 |
| F1 | 0.163 | 0.722 | 0.522 |
| Article-wise precision | 0.960 | 0.966 | 0.923 |
| Article-wise recall | 0.089 | 0.576 | 0.364 |
| Article-wise F1 | 0.163 | 0.722 | 0.522 |

### DBpedia heuristic most specific using only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | NaN | 1.000 | NaN |
| Recall | 0.000 | 0.105 | 0.000 |
| F1 | NaN | 0.190 | NaN |
| Article-wise precision | 0.000 | 1.000 | 0.000 |
| Article-wise recall | 0.000 | 0.105 | 0.000 |
| Article-wise F1 | 0.000 | 0.190 | 0.000 |

## Local support

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.769 | 0.865 | 0.819 |
| Recall | 0.472 | 0.584 | 0.497 |
| F1 | 0.585 | 0.697 | 0.618 |
| Article-wise precision | 0.777 | 0.791 | 0.764 |
| Article-wise recall | 0.472 | 0.529 | 0.470 |
| Article-wise F1 | 0.587 | 0.634 | 0.582 |

## Local support with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.852 | 0.886 | 0.833 |
| Recall | 0.428 | 0.714 | 0.616 |
| F1 | 0.570 | 0.790 | 0.709 |
| Article-wise precision | 0.852 | 0.863 | 0.837 |
| Article-wise recall | 0.429 | 0.704 | 0.666 |
| Article-wise F1 | 0.570 | 0.775 | 0.742 |

## Global support

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.767 | 0.864 | 0.819 |
| Recall | 0.473 | 0.585 | 0.500 |
| F1 | 0.585 | 0.698 | 0.621 |
| Article-wise precision | 0.774 | 0.789 | 0.762 |
| Article-wise recall | 0.473 | 0.531 | 0.473 |
| Article-wise F1 | 0.587 | 0.635 | 0.583 |

## Global support with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.843 | 0.877 | 0.822 |
| Recall | 0.429 | 0.723 | 0.628 |
| F1 | 0.569 | 0.793 | 0.712 |
| Article-wise precision | 0.844 | 0.853 | 0.826 |
| Article-wise recall | 0.431 | 0.715 | 0.678 |
| Article-wise F1 | 0.570 | 0.778 | 0.745 |

## Global (semantic parents)

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.748 | 0.798 | 0.733 |
| Recall | 0.305 | 0.371 | 0.291 |
| F1 | 0.433 | 0.506 | 0.417 |
| Article-wise precision | 0.750 | 0.784 | 0.737 |
| Article-wise recall | 0.308 | 0.387 | 0.326 |
| Article-wise F1 | 0.437 | 0.518 | 0.452 |

## Global (semantic parents) with conflicts resolved

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.844 | 0.859 | 0.821 |
| Recall | 0.236 | 0.429 | 0.360 |
| F1 | 0.369 | 0.572 | 0.500 |
| Article-wise precision | 0.844 | 0.856 | 0.821 |
| Article-wise recall | 0.239 | 0.434 | 0.370 |
| Article-wise F1 | 0.373 | 0.576 | 0.510 |

## Global support with conflicts resolved merged with DBpedia (without heuristics)

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.839 | 0.882 | 0.817 |
| Recall | 0.353 | 0.666 | 0.544 |
| F1 | 0.497 | 0.759 | 0.653 |
| Article-wise precision | 0.839 | 0.845 | 0.820 |
| Article-wise recall | 0.351 | 0.646 | 0.604 |
| Article-wise F1 | 0.495 | 0.732 | 0.696 |

## Global support with conflicts resolved merged with DBpedia (main) most specific using only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.843 | 0.897 | 0.827 |
| Recall | 0.558 | 0.721 | 0.586 |
| F1 | 0.672 | 0.800 | 0.686 |
| Article-wise precision | 0.848 | 0.851 | 0.840 |
| Article-wise recall | 0.558 | 0.711 | 0.698 |
| Article-wise F1 | 0.673 | 0.775 | 0.763 |

## Global support with conflicts resolved merged with DBpedia (both) most specific using only FirstOrderCollections

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.847 | 0.900 | 0.830 |
| Recall | 0.550 | 0.711 | 0.572 |
| F1 | 0.667 | 0.794 | 0.677 |
| Article-wise precision | 0.852 | 0.854 | 0.843 |
| Article-wise recall | 0.550 | 0.693 | 0.679 |
| Article-wise F1 | 0.668 | 0.765 | 0.752 |

## Old mapping

### Categories

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.747 | 0.784 | 0.740 |
| Recall | 0.380 | 0.517 | 0.455 |
| F1 | 0.504 | 0.623 | 0.563 |
| Article-wise precision | 0.747 | 0.781 | 0.742 |
| Article-wise recall | 0.386 | 0.518 | 0.464 |
| Article-wise F1 | 0.509 | 0.623 | 0.571 |

### Introductory sentence (definition)

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.949 | 0.931 | 0.926 |
| Recall | 0.560 | 0.953 | 0.949 |
| F1 | 0.704 | 0.942 | 0.938 |
| Article-wise precision | 0.949 | 0.931 | 0.926 |
| Article-wise recall | 0.560 | 0.953 | 0.949 |
| Article-wise F1 | 0.704 | 0.942 | 0.938 |

### Direct mapping

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.930 | 0.938 | 0.904 |
| Recall | 0.355 | 0.905 | 0.857 |
| F1 | 0.514 | 0.921 | 0.880 |
| Article-wise precision | 0.930 | 0.925 | 0.904 |
| Article-wise recall | 0.353 | 0.887 | 0.857 |
| Article-wise F1 | 0.512 | 0.905 | 0.880 |

### Infobox

| | Neutral | Permissive | Restrictive |
| --- | --- | --- | --- |
| Precision | 0.843 | 0.915 | 0.843 |
| Recall | 0.337 | 0.819 | 0.694 |
| F1 | 0.482 | 0.864 | 0.761 |
| Article-wise precision | 0.848 | 0.899 | 0.848 |
| Article-wise recall | 0.334 | 0.813 | 0.731 |
| Article-wise F1 | 0.480 | 0.854 | 0.785 |