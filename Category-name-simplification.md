## Tasks

* [Cleaning of category names](/structureddynamics/wikipedia-umbel/issues/28)

## Overview

The simplification of category names is crucial for the identification of category heads for
the following category name types:
* containing comma, e.g. *Music bands in X, Illinois*
* containing other punctuation marks, e.g. *Air Force (newspaper)*
* containing dates, e.g. *1940 Canberra air disaster*
* containing preposition *Military equipment of the Royal Australian Air Force‎*

## Approach

In order to improve parsing we've removed phrases in brackets and location specifications after commas. Location specification is defined as capitalized words after comma.

```bash
category-parsing$ ruby utils/filter_commas_and_brackets.rb -c categories.csv -o preprocessed_categories.csv
```

Prepositional phrases (PP) are removed after parsing by cutting off PP subtree. Therefore finding head methods ignore nouns in PP. 

## Results

Simplified categories:

| Action | Count | Percent of all |
| --- | --- | --- |
| Removed brackets | 22913 | 2% |
| Removed commas specifying locations | 66987 | 6% |
| Having prepositional phrase | 617085 | 57% |

[Statistics regarding category names](https://github.com/structureddynamics/wikipedia-umbel/wiki/Category-parsing-statistics-2013)

## TODO

Special treatment of categories with:

* [conjunction](/structureddynamics/wikipedia-umbel/issues/51)
* [year](/structureddynamics/wikipedia-umbel/issues/53) (or other digits)
* [slash](/structureddynamics/wikipedia-umbel/issues/54) - these are administrative categories probably