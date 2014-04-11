## Introduction

As a result of previous research efforts Structured Dynamics and Aleksander Pohl constructed manual mapping between:
* [Wikipedia categories and Umbel concepts (SD)](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/sd_categories_to_cyc.csv)
* [Wikipedia categories and Cyc concepts (APohl)](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/apohl_categories_to_cyc.csv)

These mappings are used to validate the results of automatic mapping between Wikipedia categories
and Umbel types. They can also serve as an additional source of mappings, but the aim is to replace
any manually created resources with automatically created resources, so in the long perspective 
they should only be kept for reference. Still at present they are used to create the category-based 
type assignment for the Wikipedia articles.

## Cyc to Umbel mapping

Although these mappings are very close to each other, the problem is that there is no definitive mapping 
between current version of Cyc and Umbel. The problem stems from the fact, that although based on Cyc,
Umbel uses only English names as identifiers of Cyc concepts, why external IDs should have been used.
That's why we have to first [establish mappings between Cyc and Umbel](Umbel-to-Cyc-mapping).

## SD mapping

This mapping uses "correspondsTo" predicate, which is not equivalent of "sameAs". 
Therefore there are mappings to Wikipedia categories, that are non-conceptual 
(i.e. topic categories, like car). They were removed from the mapping since they are not used to
classify the articles, that belong to the respective categories.

* [Filtered SD mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/SD_umbel_wiki_cyc_filtered.csv)
* [SD mapping converted to common format](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/sd_categories_to_cyc.csv)

Count: 1388

## A. Pohl mapping

APohl mapping establishes correspondence between Wikipedia categories and Cyc collections. 
In some cases the correspondence is not strict, since a category may be mapped to a more
general concept. The rational is that we wish to assign the type (i.e. Cyc/Umbel concept) to the
articles in that category and providing a more general type, if the exact type is missing seems to
be a sound idea. Still, if we wish to create a mapping via "sameAs" OWL predicate, such mappings should
be ommited.

[APohl mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/apohl_categories_to_cyc.csv)

Count: 2140

## Cross-validation of SD and A. Pohl mappings

[Intersection](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/intersection_categories_to_cyc.csv) (category-wise) of these manual mappings gives 887 entries. 
109 among them were [inconsistent](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/conflicts_category_wise.csv). These conflicts were [resolved manually](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/conflicts_resolution.csv). 

A. Pohl mapping [missed 501 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_apohl.csv) from SD. These mappings [were reviewed](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_apohl_reviewed.csv). 

SD mapping [missed 1253 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_sd.csv) from A. Pohl mapping. 

All these results were merged into one file yielding [2572 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/manual_reference_mapping.csv), which are used 
as reference mapping. They are used to measure the performance of the automatic mapping and
serve as supplementary mapping information.

