## Introduction

The aim of this project is providing classification for Wikipedia articles. This classification should identify for each valuable Wikipedia article at least one concept from Umbel, that is a semantic category of the article. Since Wikipedia contains descriptions of both individuals and collections, this relation is interpreted as `isa` (instance-of) or `genls` (generalization) relation. The classification will also provide ontological types for the articles (i.e. individual/collection distinction) so the relation can be properly interpreted.

## Data extraction

In order to achieve the above goal, the Wikipedia data has to be properly processed. There are many sources of classification information in Wikipedia articles. But there are also many projects aimed at extraction of the relevant data:
* [[Wikipedia dumps]]
* [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz)
* [DBpedia extraction framework](/dbpedia/dbpedia)
* [YAGO extraction framework] - probably not available for public
* [Wikiprep](http://www.cs.technion.ac.il/~gabr/resources/code/wikiprep/)
* [wmlib](https://pypi.python.org/pypi/mwlib)
* [Wikidata](http://www.wikidata.org/wiki/Wikidata:Main_Page) (this does not allow for extraction, but stores the Wikipedia-relevant data in structured format)

We use [[Wikipedia dumps]] as our primary data source. The data in Wikipedia SQL files is most up-to-data
and some of the important links (e.g. between articles and categories) are only directly present in
SQL dumps. We extract the data using our [own SQL parser](structureddynamics/wikipedia-umbel/tree/master/sql-parser) and then feed the results into Ruby Object Database.

We use [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz/) (WM) as our secondary extraction framework. Although the program is no longer actively developed, it works quite good. It uses [Apache Hadoop](http://hadoop.apache.org/) to process the data in parallel. Although its [configuration](hadoop-configuration) is not as simple, the speed gains are worth that effort. On the other hand the configuration of WM is [rather simple](wikipedia-miner-configuration). The output of the extraction are [CSV files](wikipedia-miner-summary-files), which contain many useful informations. These data are used
as supplementary source of information, especially about stats concerning link usage.

## Wikipedia categories

[[Wikipedia categories]] seem to be the most promising source for the semantic classification. The well known assumption about them (credits to Suchanek) is that if their head is in plural, they are **semantic categories**, i.e. they are good indicators of the type of entity, that is described in the Wikipedia article. So one of the task related to classification is detection of category heads, together with their modifiers, in order to identify the most important information that is carried by the category.

On the other hand, there are many categories, that do not provide information on the type of the entity. First of all, there are **topic categories**, which only indicate some semantic relation (but not isa, neither genls) that might exist between the entity and the category. They are valuable for finding relevant information in Wikipedia, but are not used to classify the article. 

There are also categories that are only relevant for the Wikipedia maintenance procedures. These are **administrative categories** and in most of the cases they lack information that could be used during the classification. However, there are important exceptions, e.g. **stubs**, that might indicate the entity type. So at least some of the administrative categories should be treated with care.

### Category pre-processing

During the pre-processing of categories we:

* blacklist administrative categories
* simplify categories that contain prepositions and commas

#### Blacklisting administrative categories

There are at least 3 tools in Wikipedia, that indicate administrative categories:

* [Wikipedia administration](http://en.wikipedia.org/wiki/Category:Wikipedia_administration) category
* [Wikipedia categories](http://en.wikipedia.org/wiki/Category:Wikipedia_categories) category
* [Wikipedia category](http://en.wikipedia.org/wiki/Template:Wikipedia_category) teplate

To filter out the administrative categories we [use 3 methods](/structureddynamics/wikipedia-umbel/tree/master/rlp/utils/categories/mark_administrative.rb):

* name pattern blacklist
* removal of categories up-to grand-children of administrative/wikipedia categories
* removal of categories including the "Wikipedia category" template

The first stage allows for removing many categories that have only administrative function, e.g.
containing "wiki" string. The second allows to directly get rid of contents of administrative categories.
However we have to stop the processing on grand-children, since the following levels contain valid 
(semantic and topic) categories. The last method allows to remove some categories that don't belong to
the administrative categories neither contain a suspected word.

The [results](Rejected-category-statistics-2013) are as follows:

* 123723 categories were marked as administrative
* 208717 concepts lost all their parent categories (but only 987 are regular articles, the other are
  redirects, lists, disambiguation, etc.)

#### Simplification of category names

TODO