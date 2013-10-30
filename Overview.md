## Introduction

The aim of this project is providing classification for Wikipedia articles. This classification should identify for each valuable Wikipedia article at least one concept from Umbel, that is a semantic category of the article. Since Wikipedia contains descriptions of both individuals and collections, this relation is interpreted as `isa` (instance-of) or `genls` (generalization) relation. The classification will also provide ontological types for the articles (i.e. individual/collection distinction) so the relation can be properly interpreted.

## Data extraction

In order to achieve the above goal, the Wikipedia data has to be properly processed. There are many sources of classification information in Wikipedia articles. But there are also many projects aimed at extraction of the relevant data:
* [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz)
* [DBpedia extraction framework](/dbpedia/dbpedia)
* [YAGO extraction framework] - probably not available for public
* [Wikiprep](http://www.cs.technion.ac.il/~gabr/resources/code/wikiprep/)
* [wmlib](https://pypi.python.org/pypi/mwlib)
* [Wikidata](http://www.wikidata.org/wiki/Wikidata:Main_Page) (this does not allow for extraction, but stores the Wikipedia-relevant data in structured format)

We use [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz/) (WM) as our primary extraction framework. Although the program is no longer actively developed, it works quite good. It uses [Apache Hadoop](http://hadoop.apache.org/) to process the data in parallel. Although its [configuration](hadoop-configuration) is not as simple, the speed gains are worth that effort. On the other hand the configuration of WM is [rather simple](wikipedia-miner-configuration). The output of the extraction are [CSV files](wikipedia-miner-summary-files), which contain many useful informations.

## Category pre-processing

TODO