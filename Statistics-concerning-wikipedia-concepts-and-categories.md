## Basic facts

* there are 740K categories in Wikipedia (2/2011)
* only 586K categories have at least one article (the rest are categories which redirect to other categories!)
* the root of the category hierarchy is called [Contents](http://en.wikipedia.org/wiki/Category:Contents)
* there are:
 * 165K concepts without any category attached
 * 68K concepts of type "List of something"
 * 13K concepts of type "Feature of something"
 * 7.7k concepts being disambiguation pages
* (some) administrative categories are called [Container categories](http://en.wikipedia.org/wiki/Category:Container_categories) (there are 3K such categories)
* categories might be roughly divided into three groups:
 * semantic categories (322K) - represent hypernymy relation (e.g. Michael Jackson - Singer) (semantic_hierarchy_merged.csv)
 * topic categories (~110K) - represent relatedness relation (e.g. War in Afghanistan - Afghanistan)
 * rubbish - represent some Wikipedia related stuff (e.g. Michael Jackson - Article feedback pilot)
* semantic categories are easily distinguishable from the other, with the fact, that the head word is in plural, e.g.
 * Polish *sciencists* killed during II World War - this is about scientists
 * II World War - there is no plural word here, this is topic category
* many relevant categories have their accompanying articles, this equivalence might be established via:
 * direct name match (with stemming) - gives ~94K matches, estimated 97% of relevant categories
 * redirect match (with stemming) - gives 27K matches, estimated 90% of irrelevant categories
 * missing (no equivalence) - rest, estimated 99,1% irrelevant categories
 * **PM** main_Cat -- check the topical/thematic concepts dataset that we have produced in DBpedia Spotlight (LREC2012 paper) http://downloads.dbpedia.org/3.8/en/topical_concepts_en.nq.bz2 - **AP**: how this is established? I haven't found that in the article
* specificity of a category might be estimated via the number of articles that belong (via transitive category childship relation) to any given category, this allows for finding most specific generalization between two categories (IPI PAN algorithm - Security and Intelligent Information Systems 2011)
