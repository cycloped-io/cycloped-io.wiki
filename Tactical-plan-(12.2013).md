**Note** so far this is the list of actions that we would like to perform. The ordering **does not** 
reflect the priority of the tasks.

* categories
  * clear category names (removal of parentheses, dashes, etc.)
  * manual/semi-automatic mapping of Wikipedia categories to Umbel types (reusing previous results)
    * combine my mapping list (covert Cyc -> Umbel) with SD mapping list
    * review missing names
       * indicate parent category if too-specific
       * create missing category in Umbel if prominent (i.e. abstract-enough)
  * identification of parent categories via matching name sub-expressions
  * filter out pseudo-plural nouns (e.g. Mathematics)
  * include pseudo-singular nouns (e.g. Aircraft)
  * use cross-lingual data to identify prominent categories and mapping improvement
  * review eponymous categories (i.e. corresponding article has a classification that should be checked
    against super-categories)
  * parse stub-like categories
  * assign category-based umbel Concepts
* first sentence parsing - *genus proximum* identification
  * extract *genus proximum*
  * disambiguate *genus proximum* vs. Umbel type
    * direct mapping
    * indirect mapping via Wikipedia
  * assign *gensu proximu* based umbel Concepts
  * review articles that lack *genus proximum*
* list pages
  * identify list pages
  * map list pages to Umbel types 
  * assign list-page based Umbel type
* disambiguation pages
  * identify disambiguation pages
  * map parts of DP to Umbel types
  * assign DP based Umbel type
* infoboxes + DBpedia categories
  * review missing infobox mappings
  * review missing DBpedia ontology mapping
  * assign infobox and DBpedia based Umbel type
* schema.org mapping
  * review and expand mapping between Umbel types and schema.org types
* type indication in name
  * compute stats regarding parentheses in names
  * map most frequent names to umbel types
  * assign name based Umbel type
* cross-validation 
  * review the existing algorithm
  * cross-validate the assignments
  * compute statistics, regarding articles and categories
* text-based classification
  * for each Umbel Super Type train a classifier based on articles that are classified using the best 
    classification methods
  * assign SuperType based on the classifier
* for articles lacking two or more classification sources assing SuperType and cross-validate with 
  the existing classification source (probably a category)
* validate the results using previous validation data
* use cross-lingual data where applicable and repeat the relevant steps