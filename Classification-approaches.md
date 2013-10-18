**Note:** This is a work-in-progress document. It contains some old ideas, that were developed in the original research. However some remarks are still important. 

== Goal  ==

For each article in Wikipedia provide at least one collection from Cyc/Umbel/DBpedia which is its semantic category (broader concept in case of concepts/class in case of instances). So we have to discover a rule that assigns the proper collection for each article.

== Candidate Cyc collections ==

There are several sources of candidate semantic categories:
* infoboxes - they indicate with very high level of accuracy the proper semantic categories of instances, they are extracted by the DBpedia extraction framework, e.g.
** Autism -> Infobox_**Disease**
* first sentence of an article - it is a form of a definition and in most of the articles has the category  explicitly stated, e.g. 
** Autism is a **disorder of neural development** characterized by impaired social interaction and communication and by restricted and repetitive behavior.
* Wikipedia categories - many of them are semantic categories of the article, but not all, e.g. Autism:
** Autism
** **Neurological disorders**
** **Communication disorders** 
** Mental illness diagnosis by DSM and ICD
** **Pervasive developmental disorders**
** **Neurological disorders in children**
* Cyc-Wikipedia mapping - if both resources describe the same concept and they are matched, the category might be taken directly from Cyc, e.g. #$Autism:
** #$AilmentCondition
** #$ChronicCondition