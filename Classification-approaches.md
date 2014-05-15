**Note:** This is a work-in-progress document. It contains some old ideas, that were developed in the original research. However some remarks are still important. 

## Goal

For each article in Wikipedia provide at least one collection from Cyc/Umbel/DBpedia which is its semantic category (broader concept in case of concepts/class in case of instances). So we have to discover a rule that assigns the proper collection for each article.

## Candidate Cyc collections

There are several sources of candidate semantic categories:
* infoboxes - they indicate with very high level of accuracy the proper semantic categories of instances, they are extracted by the DBpedia extraction framework, e.g.
 * Autism -> Infobox_**Disease**
* first sentence of an article - it is a form of a definition and in most of the articles has the category  explicitly stated, e.g. 
 * Autism is a **disorder of neural development** characterized by impaired social interaction and communication and by restricted and repetitive behavior.
* Wikipedia categories - many of them are semantic categories of the article, but not all, e.g. Autism:
 * Autism
 * **Neurological disorders**
 * **Communication disorders** 
 * Mental illness diagnosis by DSM and ICD
 * **Pervasive developmental disorders**
 * **Neurological disorders in children**
* Cyc-Wikipedia mapping - if both resources describe the same concept and they are matched, the category might be taken directly from Cyc, e.g. #$Autism:
 * #$AilmentCondition
 * #$ChronicCondition
* list-pages - there are thousands of pages that are just lists of objects of a given type, e.g.
 * [List of anthropologists](http://en.wikipedia.org/wiki/List_of_anthropologists)
* disambiguation-pages - there are also many disambiguation pages that include hints on the category of
  the objects, e.g.
 * [Washington (disambiguation)](http://en.wikipedia.org/wiki/Washington_%28disambiguation%29)
* indication of type in the name of an article - many ambiguous names have a type hind included in their 
  canonical Wikipedia name, e.g.
 * [Washington, D.C. (novel)](http://en.wikipedia.org/wiki/Washington,_D.C._%28novel%29)
* article structure - concepts of same semantic type share similar category structure and have similar
 words in the first paragraphs of the article, e.g.
 * [Berlin](http://en.wikipedia.org/wiki/Berlin)
    * etymology
    * geography
    * history
    * politics
    * economy
    * infrastructure
    * demographics
    * education 
    * culture
    * notable people
 * [Warsaw](http://en.wikipedia.org/wiki/Warsaw)
    * etymology and names
    * history
    * geography
    * demographics
    * municipal government
    * politics
    * transport
    * infrastructure
    * religion
    * leisure activities

### Category mapping improvements

#### Combine global heuristics with global support

This will take the best elements from both global support and global heuristic. Namely only for categories
that don't have a mapping after global support computation the mapping will be determined based on their
semantic parents. What has to be defined is the way the actual mappings is selected from the competing
mappings (since there might be many semantic parents for one category).

#### Computation of negative support

During support computation we only include positive matches in the results. But also negative matches
should be included. Namely, when an instance has a match with a Cyc term, all its types should be checked with `disjoint-with?` call against the proposed mapping. If there is at least one such type, a negative 
support should be registered.

### Fuzzy mapping / systematic polysemy

This is a new idea, not implemented yet.

The main idea is to not assign single mapping to individual Wikipedia categories. Especially 
high level categories are ambiguous in the sense, that they contain resources of contradicting
types. Cyc usually reports both types as candidates for the mapping and they both receive non-zero
support. So far, during the mapping procedure we select only on "valid" mapping. 
In could be better to keep both mappings (these applies to all mappings with non-zero support if 
there are such, and all mappings if there are no mapping with non-zero support). 

During the article type assignment phase the articles would receive all types with the appropriate
weights and when deciding which types should be kept, the assignments would be partitioned into
non-conflicting groups and each group would receive the support of its elements. Only then
the final decision would be made. What is more, we would be able to account for contradicting
but connected groups, like in the case of institutions (building vs. community). 

This idea may be applied in simplified manner, when only one mapping is selected, but its support
(or weight) is kept. Personally I (Aleksander) think that the weight should be computed as log
of the support the mapping received during the disambiguation. There is a problem of 
providing weights for mappings that come from different sources (DBpeida, etc.) In such cases (i.e. 
manual or semi-manual mappings) we could assign average weights of automatic mappings
reaching the best performance.

### Use logistic regression text classifier

Nothman et al. in paper ("Learning multilingual named entity recognition from Wikipedia") regarding multilingual NER consider 3 approaches towards coars-grained entity classification:
* category key-words - categories are inspected (their parents and grand-parents, and so on), if a threshold for a particular category is exceeded the appropriate type is applied; the research article contains the list of use key-words
* keyword-bootstrapping - some features (category plural heads and types identified in first sentence) are used to train a classifier that is the used to classify the articles
* text categorization - bag-of-words model taken from the first paragraph, section names, infoboxes, sidebar and taxobox is developed in supervised setting (log-linear classifier)

The authors claim that the last model performs the best (95% on coarse-types level) both in monolingual and multilingual setting. The problem connected with this approach is the need for manually type large number of example articles. However it might be overcame if we used the examples produced by the best classification methods combination (i.e. categories + infoboxes), to generate the training examples. Then a 1-versus-all (e.g. log-linear) classifier with high threshold could be used to classify the articles to coarse-grained categories. These would be checked against Wikipedia category-based classification (i.e. would take the role of infboxes in articles that lack an infobox).

Additional remarks: Nothman et al. indicate, that the classification for an article can be taken not only from its categories, but also from categories that are attached to the corresponding Wiki-category (if it exists). Although this is true only for well defined articles, such categorisation might be a valuable source for classification.