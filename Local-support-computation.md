## Overview

Local support computation operates on the level of individual categories, i.e. each category is 
mapped to zero, one or more Cyc terms by taking into account only local features of the category.
These features are:
* immediate parent categories
* immediate child categories
* articles directly belonging to the category

The mapping procedure is as follows:
* using the name of the category a set of Cyc candidate terms is generated
* candidates are filtered out in order to remove terms that are not likely to be types of articles
  (e.g. individuals)
* the remaining terms are disambiguated using the match between local features of the category
  and the corresponding information in Cyc

The category mapping is implemented in [category-mapping](/structureddynamics/wikipedia-umbel/tree/master/category-mapping) subproject, while the script implementing the local support is located in
[utils/local_support.rb](/structureddynamics/wikipedia-umbel/blob/master/category-mapping/utils/local_support.rb).

## Name mapping

The name of the category is mapped using two methods
* exact match between the name and the Cyc term (Cyc's `find-constant`)
* denotation match between the name and the Cyc term (Cyc's `denotation-mapper`)

First of all the head of the name is converted to a singular form and then the methods are
applied in sequence. Moreover, if these methods yield empty set of candidates, 
the name is simplified gradually and then the methods are applied once again. 

E.g. the name **Polish film directors from Warsaw** is simplified as follows:
* Polish film directors from Warsaw
* Polish film directors
* film directors
* directors

Moreover, if the name includes two or more head nouns, the candidates produced for the nouns are
combined and the most specific common generalization is given as the replacement for the multiple candidates.

## Candidate terms filtering

The candidate Cyc terms may be filtered based on the following features:
* they are not Cyc's collections
* they are not mapped to nouns 
* they are generalizations of other candidate terms
* they start with a lower case (these are predicates and namespaced concepts)
* they are a `rewriteOf` some other candidate term
* they end with `Fn` suffix, indicating they are functions
* they are blacklisted (e.g. too general)

Removal on non-collections is due to the fact, that the categories represent *types* of things, 
which in Cyc (in most, but not all cases, e.g. colors and units of measure are kinds of "things"
that are general, but also are individuals) are represented by *collections*. 

Removal of terms not mapped to nouns stems from the fact, that the category heads are nouns. It
does not make sense to map them to say verbs. This removes a kind of ambiguity which is quiet 
common in English, e.g. "book" can be mapped to a "book" noun and a "book" verb. The second mapping
does not make sense in these circumstances so is removed.

The problem is that OpenCyc (unlike ResearchCyc) doesn't have a link between the concept and the
description of the corresponding word. As a result we use a heuristic to detect the part of speech
of a given term. By utilizing the `prettyString` predicate, we are able to tell apart verbs from 
nouns.

The *most-specific* filtering stems from the fact, that there are 
cases that two related concepts, one being the
generalization of the other have the same corresponding name. In such cases we prefer to map to the
more specific term, so the more general term is removed.

The selection of filters is controlled when running the `utils/local_support.rb` script.

## Disambiguation

The candidate generation procedure together with term filtering does not guarantee that the set 
of candidate terms contains only one term, thus we need to establish preference between the
candidates. The preference is computed using the local information available both for the 
source Wikipedia category and the target Cyc term. We assume that the match between the 
entities in two knowledge bases (KB) is better when at least some of the relations from the source 
KB (Wikipedia) are reflected in the target KB (Cyc in that case). 

We use *immediate Wikipedia category parents*, *immediate Wikipedia category children* and *Wikipedia articles* belonging directly to the given category as the source relations. It should be noted, that
these entities are not yet mapped to Cyc (i.e. each category is processed separately), so 
we have to map them. To simplify the process, we use the same candidate discovery technique and
filtering (e.g. with the exception in case of articles, where we don't filter out non-collections), but
we do not apply any disambiguation, since that would yield a never-ending recursive procedure. 
What is more, we remove the context terms that are the same as the candidate terms for the category.
This is because in Cyc every category (trivially) generalizes to itself, so such information doesn't
have any value for the disambiguation.

Then we compare the relations between the Wikipedia category and its context entities and the
corresponding Cyc terms. In case of child/parent categories we use `genls` (generalization) Cyc
relation, preserving the role of the respective categories. In case of articles we use `isa` 
(instantiation) Cyc relation, assuming that the category is a collection and the articles its instances.


This way we can compute the number of matching relations and establish a preference among the 
remaining candidates. 

As a result each Wikipedia category belongs to one of the following groups:
* missing any candidate Cyc terms - the category name doesn't have a correspondent name in Cyc
* missing any validated Cyc terms - there are candidate terms, but none of them was supported
  by a match between the relations
* with one validated Cyc term - such mapping is very strong, since it is validated and unambiguous
* with many validated Cyc terms - the ambiguity remained, but there might be preference due
  to the different number of validated relations

Several sets of mappings may be produced based on these distinctions, yielding mappings with
different precision.

## Results

The [statistics of the local support computation](Category-mapping-statistics-2013#local-support) are available in statistics section. The [results of local support
computation](Download#wikipedia-categories---cyc-concepts) are available in the download section.