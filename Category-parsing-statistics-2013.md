## Simple statistics on category names

* number of categories: 1 845 823
* number of categories with 0 pages and 0 subcategories: 769 453
* number of categories with >0 pages or >0 subcategories: 1 076 297
 * LIKE % stubs : 12 001
 * LIKE % articles : 37 832
 * LIKE % by % : 67 246
 * LIKE % in % : 33 9905
 * LIKE % of % : 170 827
 * REGEXP ^[0-9]{4}[^0-9] : 166 795

### Parsed with Stanford Parser

| Category names having | Count |
| --- | --- |
| preposition phrase | 617085 |
| "," | 74565 |
| ":" | 1845 |
| "--" | 17595 |
| brackets | 22767 |
| recognized word as VBZ (e.g. matches, shows) | 3624 |
| all | 1076297 |

## Syntactic trees

We performed statistics about all syntactic trees of category names. Top 10:

| Tree (NP-only) | Count |
| --- | --- |
|(NP (NP=H (NNS=H )) (PP (IN=H ) (NP (NNP=H ))))| 44925|
|(NP (JJ ) (NNS=H ))| 39851|
|(NP (NNP ) (NNP ) (NNS=H ))| 33771|
|(NP (NNP ) (NNP=H ))| 33019|
|(NP (NP=H (CD=H )) (PP (IN=H ) (NP (NNP=H ))))| 26686|
|(NP (NP=H (JJ ) (NNS=H )) (PP (IN=H ) (NP (NNP=H ))))| 25541|
|(NP (NP=H (NNP=H )) (PP (IN=H ) (NP (NNP=H ))))| 25101|
|(NP (NNP=H ))| 22086|
|(NP (NP=H (CD ) (NNS=H )) (PP (IN=H ) (NP (NNP=H )))) | 20833|
|(NP (JJ ) (NN ) (NNS=H ))| 19723|

However there is 28426 different trees. First 100 covers 66% category names.

Statistics in ODS format:
* [All trees](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_all.csv?raw=true)
* [Trees classified as postive](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_ok.csv?raw=true)
* [Trees classified as negative](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_error.csv?raw=true)