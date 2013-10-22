## Introduction

The aim of this project is providing classification for Wikipedia articles. This classification should identify for each valuable Wikipedia article at least one concept from Umbel, that is a semantic category of the article. Since Wikipedia contains descriptions of both individuals and collections, this relation is interpreted as `isa` (instance-of) or `genls` (generalization) relation. The classification will also provide ontological types for the articles (i.e. individual/collection distinction) so the relation can be properly interpreted.

## Data extraction

In order to achieve the above goal, the Wikipedia data has to be properly processed. There are many sources of classification information in Wikipedia articles. But there are also many projects aimed at extraction of the relevant data:
* Wikipedia Miner
* DBpedia extraction framework
* YAGO extraction framework
* Wikidata
* Wiki-prop 

We use [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz/) (WM) as our primary extraction framework. Although the program is no longer actively developed, it works quite good. It uses [Apache Hadoop](http://hadoop.apache.org/) to process the data in parallel. Although its [configuration](hadoop-configuration) is not as simple, the speed gains are worth that effort. On the other hand the configuration of WM is [rather simple](wikipedia-miner-configuration). The output of the extraction are [CSV files](wikipedia-miner-summary-files), which contain many useful informations.

TODO next task - description of ROD.