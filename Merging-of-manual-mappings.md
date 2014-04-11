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


* [SD mapping converted to Cyc](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/manual_umbel_wiki_cyc.csv)
* [Filtered SD mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/SD_umbel_wiki_cyc_filtered.csv)
* [SD mapping converted to common format](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/sd_categories_to_cyc.csv)

Conversion from Umbel to Cyc:
```bash
category-mapping$ utils/convert_umbel_mappings_to_cyc.rb -f wikipediaCategories.n3 -m manual_umbel_wiki_cyc.csv -e missing.csv [-p port] [-h host]
```


Filtering of the data:
```bash
category-mapping$ ./utils/filter_sd_mapping.rb -f mapping.csv -o filtered_mapping.csv
```

Conversion of the data to [[common mapping format]]:
```bash
category-mapping$ ./utils/convert_sd_mapping.rb -f mapping.csv -o converted_mapping.csv
```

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

## Cross validation

The comparison between the mappings:

```bash
category-mapping$ ./utils/compare_mappings.rb -a first_mapping.csv -b second_mapping.csv -c conflicts.csv -i intersection.csv -d missing_in_first.csv -e missing_in_second.csv
```

Cross validation results are discussed on separate [page containing merging results](manual-mapping-results-2014).
