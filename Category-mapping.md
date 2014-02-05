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

First of all the head of the name is converted to a singular form and then the methods are
applied in sequence. Moreover if these methods yield empty set of candidates, 
the name is simplified (so far only to its head) and then the methods are applied once again. 

### Candidate terms filtering

The candidate Cyc terms are filtered in order to remove:
* terms that are not Cyc's collections
* terms that are not mapped to nouns
* terms that are generalizations of other candidate terms

Removal on non-collections is due to the fact, that the categories represent *types* of things, 
which in Cyc (in most, but not all cases, e.g. colors and units of measure are kinds of "things"
that are general, but also are individuals) are represented by *collections*. 

Removal of terms not mapped to nouns stems from the fact, that the category heads are nouns. It
does not make sense to map them to say verbs. This removes a kind of ambiguity which is quiet 
common in English, e.g. "book" can be mapped to a "book" noun and a "book" verb. The second mapping
does not make sense in these circumstances so is removed.

The problem is that OpenCyc (unlike ResearchCyc) doesn't have a link between the concept and the
description of the corresponding word. As a result we use a heuristic to detect the part of speech
of a given term. By utilizing the prettyString predicate, we are able to tell apart verbs from 
nouns.

The last reduction stems from the fact, that there are cases that two related concepts, one being the
generalization of the other have the same corresponding name. In such cases we prefer to map to the
more specific term, so the more general term is removed.

## Global heuristics