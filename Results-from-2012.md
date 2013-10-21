## Basic facts

* there are 740K categories in Wikipedia (2/2011)
* only 586K categories have at least one article (the rest are categories which redirect to other categories!)
* the root of the category hierarchy is called [[http://en.wikipedia.org/wiki/Category:Contents|Contents]]
* there are:
 * 165K concepts without any category attached
 * 68K concepts of type "List of something"
 * 13K concepts of type "Feature of something"
 * 7.7k concepts being disambiguation pages
* (some) administrative categories are called [[http://en.wikipedia.org/wiki/Category:Container_categories|Container categories]] (there are 3K such categories)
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

## Mapping categories to Cyc terms

The motivation for the  mapping is providing better categorization for Wikipedia articles. Having the articles with many proper terms attached allows for carrying out sophisticated inferences using Cyc. 
The goal of the mapping is providing Cyc terms that cover at least the semantic categories. Having such knowledge, we may indirectly indicate the Cyc terms that are generalizations/collections of the articles.

The mapping might be established via the following methods:
* direct mapping between category and term - this is generated automatically and **validated** manually for the top semantic and topic categories. So far:
 * 2027 semantic categories (out of 3541) were manually mapped (semantic_category_mapping_cyc_ids.csv)
 * 1030 topic categories (out of 2144) were manually mapped, these are mostly names of geographic locations
* mapping via parent semantic category - if semantic parent is established and has Cyc term attached, the category is a specialization of the Cyc term
 * there are 259K such categories (out of 322K)
* mapping via equivalent article - if the article is connected with Cyc terms, the category should "be the same", so it should have the same categorization
 * 38K has an infobox attached (37,8K with a kind mapped to a Cyc term)
 * 11K with direct Cyc synonym
 * 16,7K with a Cyc term inferred from the definition
 * 53K any of the above

## Cross validating categories

### Infobox vs. semantic categories

* 1.7M concepts were cross-validated (cross_checked_infobox_vs_categories.txt)
 * 1.47M have at least one matched category
 * note that stats  are not compatible (with term):
  * valid: 905464
  * weak_valid: 127605
  * soft_valid: 55922
  * invalid: 38214 
  * unconfirmed: 1706
 * without term in ROD (???): (**AP:** not sure what I mean here :()
 * valid: 1359 K
  * weak_valid: 174 K
  * soft_valid: 112 K
  * invalid: 66.6 K !!! - **there are invalid infoboxes**
  * unconfirmed: 3 K
* 180K semantic categories were checked (out of 259K mapped) (these groups may overlap)
 * **# +** means number of positive validations, i.e. via generalization relation, 
 * **# -** means number of negative validations, i.e. via disjoint-with relation
 * 132K have hard-positive validation (i.e. genls in first merge)
 * 20K have positive validation (i.e. genls in the second merge)
 * 7.4K have soft-positive validation (i.e. # + > # -) 
 * 1.26K confused (i.e. # + =~ # - , 37 with # +/- > 10, 150 with # +/- > 4; need manual inspection)
 * 1K have soft-negative validation (i.e. # - > # +)
 * 19K have hard-negative validation (i.e. only rejects, 12K with # - > 1, 1.9K with # - > 10)
* confirmation/rejection scheme:
 * hard-positive are confirmed
 * positive are confirmed if # + > 2
 * hard-negative are rejected if # - > 2
 * this gives **155K validated categories**

### Synonyms vs. semantic categories
* 25.4K terms were checked in total (out of 35K):
 * 17710 Individuals
 * 7688 Collections
 * 13K have positive validation (# - = 0, # + > 0)
 * 1.3K have soft-positive validation (# - > 0, # + > 0)
 * 4.6K have negative validation (# - > 0, # + = 0)
 * 6.5K are unconfirmed (# -/+ = 0)
 * note: only 56 are positively verified concepts that have a category attached that misses a mapping :(
* confirmation/rejection scheme for **concept ~ term** mapping:
 * positive and soft-positive are confirmed
 * negative are rejected
* 21.8K Wikipedia categories were checked
 * 15K hard-positive
 * 1.4K soft-positive
 * 0.9K confused
 * 4K soft-negative (probably they include hard-negative categories, due to error in the alg.)
* confirmation/rejection scheme for categories:
 * hard-positive are confirmed
 * soft-positive are confirmed if # + > 2
 * no rejects! (due to the fact, that the mapping - concept ~ term is questionable)
 * this gives **18K validated categories** (**4.5K new** regarding infobox cross validation)

### Definitions vs semantic categories

* 247K concepts were cross validated (out of 397K - this excludes list_of, feature_of and concepts with infobox)
 * 146K have positive validation (# - = 0, # + > 0)
 * 8K have soft-positive validation (# - > 0, # + > 0)
 * 60K have negative validation (# - > 0, # + = 0)
 * 33K are unconfirmed (# -/+ = 0)
* confirmation/rejection scheme for **candidate category ~ term** mapping:
 * positive are confirmed with # + > 10 and # + > # -
 * this gives 1K mappings (concept_mapping_from_terms_vs_catgories.txt - should be reviewed)
 * note: only 89 are positively verified concepts that have a category attached that misses a mapping :(
* 66K Wikipedia categories were checked
 * 30K hard-positive
 * 7.3K soft-positive
 * 5K confused
 * 2.9K soft-negative
 * 20K hard-negative
* confirmation/rejection scheme for categories:
 * hard-positive are confirmed
 * soft-positive are confirmed if # + > 2
 * no rejects! (due to the fact, that the mapping - concept ~ semantic category ~ term is questionable)
 * this gives **45.5K validated categories** (**19.3K new** regarding infobox and synonym cross validation)

### Categories only

*  742K concepts were analyzed
 *  593K positive (i.e. concept with one or more categories with **confirmed** status)

### Summary

* positive concepts categorizations
 * [[http://klon.wzks.uj.edu.pl/wiki-types/types_infobox.nt.bz2|infobox 1470K]]
 * [[http://klon.wzks.uj.edu.pl/wiki-types/types_direct.nt.bz2|synonym 14K]]
 * [[http://klon.wzks.uj.edu.pl/wiki-types/types_definition.nt.bz2|terms 154K]]
 * [[http://klon.wzks.uj.edu.pl/wiki-types/types_categories.nt.bz2|categories 593K]]