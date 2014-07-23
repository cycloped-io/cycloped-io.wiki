## Final results 

### Mapping

#### Manual mapping between Wikipedia Categories and Cyc concepts

The mappings between Wikipedia na Cyc manually created by SD and A. Pohl and manually merged.
They are used to verify the precision and recall (wrt categories) of the
automatic mapping algorithms. They are also used as a supplementary source of mappings for the 
classification.

* [merged manual mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/manual_reference_mapping.csv) - Wikipedia Categories - Cyc concepts

## Intermediate results

### Mapping

#### Umbel reference concepts - Cyc concepts mapping

This is the mapping between Cyc concepts and Umbel reference concepts. We use that mapping since
we use Cyc as the reference resource (thanks to its inference engine, etc.), but the final classification
should have links to Umbel. So this mapping will be used to convert the classification results to 
Umbel terminology.

Although Umbel is based
on Cyc, both of the ontologies diverged during the past several years, so we need them to know
what are the differences and eventually bridge the occurring gaps. 

These are not final results, since some ambiguities still has to be resolved.

* [Umbel to Cyc automatic mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping.csv) - **26072** mappings created automatically - the concepts exist in both
  ontologies
* [Ambiguous mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_ambiguous.csv) - 
  **24** mappings that are ambiguous and need manual resolution
* [Concepts missing in Cyc](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_missing.csv) - 
  **195** concepts that are present in Umbel, but are missing
  in Cyc, some of them might have been removed, while some of the need to be transfered to Cyc.
* [Cyc to Umbel mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/cyc_to_umbel_mapping.csv) - **25992** - the difference wrt Umbel to
  Cyc comes from the fact, that some Cyc
  term have more than one mapping to Umbel concept. This file lacks such ambiguities.

#### DBpedia ontology classes - Umbel reference concepts

DBpedia uses Wikipedia infoboxes exclusively to provide types for DBpedia resources. Since there is
no reason to replicate that procedure here, we use the final products of DBpedia as input to our
algorithms. This mapping is used to convert type assignments from DBpedia to Umbel. 

* [DBpedia ontology - Umbel mappings](/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/sd_dbpedia_class_mapping_annotated.csv) - annotated mappings from DBpedia to Umbel (not original, it is edited for automatic conversion to Cyc)

#### DBpedia ontology classes - Cyc concepts

Since Cyc terms are used internally in the whole process, we also provide mappings between DBpedia
classes and Cyc terms. 

* [DBpedia ontology - Cyc mappings (old)](/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/apohl_dbpedia_class_cyc_mapping.csv) - A. Pohl mapping from previous research. Used to compare
  current mappings with the old ones. Uses Cyc names.
* [DBpedia ontology - Cyc mappings (old) - missing](/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/apohl_dbpedia_class_cyc_missing.csv) - mappings missing in the previous research.
* [DBpedia ontology - Cyc mappings](/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/sd_dbpedia_class_cyc_mapping.csv) - mapping created on the basis of new DBpedia - Umbel mapping 
  and Umbel - Cyc mapping. Uses Cyc external ids.

#### Wikipedia categories - Cyc concepts automatic mapping

The automatic mapping between Wikipedia categories and Cyc concepts:

* [local support results](/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/automatic_mapping/local_support.csv) - results of the mapping with local heuristic applied

### Classification

#### DBpedia

* [dbpedia_instances_heuristic_to_cyc.csv.tgz](http://klon.wzks.uj.edu.pl/wiki-types/dbpedia_instances_heuristic_to_cyc.csv.tgz)
* [dbpedia_instances_to_cyc.csv.tgz](http://klon.wzks.uj.edu.pl/wiki-types/dbpedia_instances_to_cyc.csv.tgz)

### Extraction

#### SQL extraction results

The structure of these files is based on [Hadoop-CSV dumps](Wikipedia-miner-summary-files) 
produced by Wikipedia miner, but converted to plain CSV format.

* [pages.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/pages.csv.gz)
* [articleParents.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/articleParents.csv.gz)
* [categoryParents.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/categoryParents.csv.gz)
* [childArticles.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/childArticles.csv.gz)
* [childCategories.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/childCategories.csv.gz)
* [templates.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/templates.csv.gz)
* [translations.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/translations.csv.gz)

#### Wikipedia Miner extraction results

* [aggregated results from October 2013](http://klon.wzks.uj.edu.pl/wiki-types/wikipedia-20131019.tar.bz2)

#### Ruby object database

* [en-wiki-2013](http://klon.wzks.uj.edu.pl/wiki-types/rlp/en-2013.tar.gz)

### Wikipedia categories

#### Wikipedia administrative categories

* [administrative categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/administrative.csv.gz)
* [stub categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/stubs.csv.gz)

#### Category name parsing 

* [categories with at least one article or subcategory](http://klon.wzks.uj.edu.pl/wiki-types/categories/categories.gz)
* [all categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/parsed_categories.gz)

#### Eponymous categories

Description:
* first file: `category_id`, `article_name`
* second file (samples): `category_id`, `category_name`

Eponymous categories:

* [from templates](http://klon.wzks.uj.edu.pl/wiki-types/eponymous_from_templates.csv.gz), 
  [sample of category names](http://klon.wzks.uj.edu.pl/wiki-types/category_names_for_eponymous_from_templates.csv.gz)
* [from article-category name matches](http://klon.wzks.uj.edu.pl/wiki-types/eponymous_from_name.csv.gz),
  [sample of category names](http://klon.wzks.uj.edu.pl/wiki-types/category_names_for_eponymous_from_names.csv.gz)

### Wikipedia articles

#### Wikipedia article abstracts

These data are split into two files in order to simplify the processing by Stanford Parser (it 
only consumes the second file)

* [names of articles](http://klon.wzks.uj.edu.pl/wiki-types/resources.txt.gz)
* [abstracts of articles](http://klon.wzks.uj.edu.pl/wiki-types/abstracts.txt.gz)

#### Wikipedia articles parentheses

* [statistics of names in parentheses in Wikipedia articles](/structureddynamics/wikipedia-umbel/blob/master/article-mapping/data/parentheses_in_articles.csv)

#### Special pages

* [lists](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/list_pages.csv)
* [disambiguation pages](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/disambiguation_pages.csv)
* [indexes, outlines, glossaries and data pages](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/indexes_outlines_glossaries_data.csv)

### Cyc terms

#### Suffixes after dashes in Cyc terms

* [suffixes of Cyc terms](/structureddynamics/wikipedia-umbel/blob/master/article-mapping/data/suffixes_in_terms.csv)