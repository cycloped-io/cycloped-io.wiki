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
