## Local heuristics
 
Local mapping heuristics operate on the level of individual categories, i.e. each category is 
mapped to zero, one or more Cyc terms but taking into account only local features of the category.
These features are:
* immediate parent categories
* immediate child categories
* articles directly belonging to the category

The mapping procedure is as follows:
* using the name of the category a set of Cyc candidate terms is generated
* candidates are filtered out in order to remove terms that are not likely to be types of articles
  (e.g. invdividuals)
* the remaining terms are disambiguated using the match between local features of the category
  and the corresponding information in Cyc


### Name mapping

The name of the category is mapped using two methods
* exact match between the name and the Cyc term (Cyc's `find-constant`)
* denotation match between the name and the Cyc term (Cyc's `denotation-mapper`)

Moreover if these methods yield empty set, the name is simplified (so far only to its head) and then
the methods are applied once again. 

## Global heuristics