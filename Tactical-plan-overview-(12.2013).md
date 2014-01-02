**Note** so far this is the list of actions that we would like to perform. The ordering **does not** 
reflect the priority of the tasks.

* categories
  * ✓ clear category names (removal of parentheses, dashes, etc.)
  * ✓ manual/semi-automatic mapping of Wikipedia categories to UMBEL types (reusing previous results)
    * ✓ combine my mapping list (covert Cyc -> UMBEL) with SD mapping list 
    * ✓ review missing names
       * ✓ indicate parent category if too-specific
       * ✓ create missing category in UMBEL if prominent (i.e. abstract-enough)
  * ✓ identification of parent categories via matching name sub-expressions
  * ✓ filter out pseudo-plural nouns (e.g. Mathematics)
  * ✓ include pseudo-singular nouns (e.g. Aircraft)
  * ✓ use cross-lingual data to identify prominent categories and mapping improvement
  * ✓ review eponymous categories (i.e. corresponding article has a classification that should be checked
    against super-categories)
  * ✓ parse stub-like categories
  * ✓ assign category-based UMBEL Concepts
  * ✓ post-process compound categories
* ✓ first sentence parsing - *genus proximum* identification
  * ✓ extract *genus proximum*
  * ✓ disambiguate *genus proximum* vs. UMBEL type
    * direct mapping
    * indirect mapping via Wikipedia
  * ✓ assign *genus proximum* based UMBEL Concepts
  * ✓ review articles that lack *genus proximum*
* ✓ list pages
  * ✓ identify list pages
  * ✓ map list pages to UMBEL types 
  * ✓ assign list-page based UMBEL type
* ✓ disambiguation pages
  * ✓ identify disambiguation pages
  * ✓ map parts of DP to UMBEL types
  * ✓ assign DP based UMBEL type
* ✓ infoboxes + DBpedia categories
  * ✓ review missing infobox mappings
  * ✓ review missing DBpedia ontology mapping
  * ✓ assign infobox and DBpedia based UMBEL type
* ✓ schema.org mapping
  * ✓ review and expand mapping between UMBEL types and schema.org types
* ✓ type indication in name
  * ✓ compute stats regarding parentheses in names
  * ✓ map most frequent names to UMBEL types
  * ✓ assign name based UMBEL type
* ✓ cross-validation 
  * review the existing algorithm
  * ✓ investigate probabilistic soft logic approach 
     http://videolectures.net/iswc2013_pujara_graph_identification/
  * ✓ cross-validate type assignments
  * ✓ compute statistics, regarding articles and categories
* ✓ text-based classification
  * ✓ for each UMBEL Super Type train a classifier based on articles that are classified using the best 
    classification methods
  * ✓ assign SuperType based on the classifier
* ✓ for articles lacking two or more classification sources assign SuperType and cross-validate with 
  the existing classification source (probably a category)
* ✓ validate the results using previous validation data
* use cross-lingual data where applicable and repeat the relevant steps

[1] https://github.com/structureddynamics/wikipedia-umbel/blob/master/SD-UMBEL-Wikipedia-Mappings/4-Summaries/Files/Summary_Lists_Assignments_20101219.xls