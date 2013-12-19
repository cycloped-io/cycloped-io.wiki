**Note** so far this is the list of actions that we would like to perform. The ordering **does not** 
reflect the priority of the tasks.

* categories
  * clear category names (removal of parentheses, dashes, etc.)
  * manual/semi-automatic mapping of Wikipedia categories to UMBEL types (reusing previous results)
    * combine my mapping list (covert Cyc -> UMBEL) with SD mapping list
    * review missing names
       * indicate parent category if too-specific
       * create missing category in UMBEL if prominent (i.e. abstract-enough)

**Mike:** I assume this step occurs near the close of the categories effort, and is not solely dependent on the items above
  * identification of parent categories via matching name sub-expressions
  * filter out pseudo-plural nouns (e.g. Mathematics)
  * include pseudo-singular nouns (e.g. Aircraft)
  * use cross-lingual data to identify prominent categories and mapping improvement

**Mike:** I know this is a key objective, but expansion into multiple languages can also be a time and effort sinkhole
  * review eponymous categories (i.e. corresponding article has a classification that should be checked
    against super-categories)

**Mike:** yes, and I also think these circumstances also suggest the proper article to link to the corresponding UMBEL concept where the match occurs
  * parse stub-like categories
  * assign category-based UMBEL Concepts
* first sentence parsing - *genus proximum* identification
  * extract *genus proximum*
  * disambiguate *genus proximum* vs. UMBEL type
    * direct mapping
    * indirect mapping via Wikipedia
  * assign *genus proximum* based UMBEL Concepts
  * review articles that lack *genus proximum*

**Mike:** not familiar with this approach; some expansion and discussion of usefulness/role would be helpful
* list pages
  * identify list pages
  * map list pages to UMBEL types 
  * assign list-page based UMBEL type
* disambiguation pages
  * identify disambiguation pages
  * map parts of DP to UMBEL types
  * assign DP based UMBEL type
* infoboxes + DBpedia categories
  * review missing infobox mappings
  * review missing DBpedia ontology mapping
  * assign infobox and DBpedia based UMBEL type
* schema.org mapping
  * review and expand mapping between UMBEL types and schema.org types

**Mike:** I commit to undertake this step; review is good and welcomed
* type indication in name
  * compute stats regarding parentheses in names
  * map most frequent names to UMBEL types
  * assign name based UMBEL type

**Mike:** look to the lists that were already developed as part of the SD spreadsheet on UMBEL mappings [1]; many of these assignments have already been made
* cross-validation 
  * review the existing algorithm
  * cross-validate the assignments
  * compute statistics, regarding articles and categories
* text-based classification
  * for each UMBEL Super Type train a classifier based on articles that are classified using the best 
    classification methods
  * assign SuperType based on the classifier
* for articles lacking two or more classification sources assign SuperType and cross-validate with 
  the existing classification source (probably a category)
* validate the results using previous validation data
* use cross-lingual data where applicable and repeat the relevant steps

**Mike:**: again, be careful of this being a black hole of effort

[1] https://github.com/structureddynamics/wikipedia-umbel/blob/master/SD-UMBEL-Wikipedia-Mappings/4-Summaries/Files/Summary_Lists_Assignments_20101219.xls