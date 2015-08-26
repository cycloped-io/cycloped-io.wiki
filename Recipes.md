## Wikipedia data loaded to ROD

1. [Install Ruby](/structureddynamics/wikipedia-umbel/wiki/Tools#wiki-ruby-programming-language)
1. [Download Wikipedia dumps](/structureddynamics/wikipedia-umbel/tree/master/rlp#download)
1. [Compile content_offset script](/structureddynamics/wikipedia-umbel/tree/master/sql-parser#ragel)
1. [Extract data from SQL files](/structureddynamics/wikipedia-umbel/tree/master/sql-parser#scripts)
1. [Install Berkeley DB](/structureddynamics/wikipedia-umbel/wiki/Tools#berkeley-db)
1. [Load data to ROD](/structureddynamics/wikipedia-umbel/tree/master/rlp#loading)

[Script dependency graph](http://equationmap.com/#hBI4KuJMgw)

tl;dr

* install Ruby
* install Berkeley DB

```bash
wiki$ export WIKI_DATA=/path/to/data
wiki$ export WIKI_DB=/path/to/db
wiki$ export WIKI_LANG=en
wiki$ export WIKI_CONFIG=/path/to/en.yml
wiki$ bundle
wiki$ rake download
wiki$ cd ../sql
sql$ bundle
sql$ rake compile
sql$ rake
sql$ cd ../wiki
wiki$ rake
```

## Eponymous links discovery

1. Extract eponymous links based on template inclusion from SQL dumps
2. Find article names in category names
3. Filter eponymous links from category-article matches
4. Convert template-links to common format
5. Convert category-article matches to common format
6. Load both to ROD

[Full description](/cycloped-io/cycloped-io/wiki/Eponymous-category-linking)

tl;dr

```bash
sql$ rake extract:eponymy # by default is extracted in the default task
sql$ cd ../compound-categories
compound-categories$ bundle
compound-categories$ rake pattern:entities pattern:eponymy
compound-categories$ cd ../wiki
wiki$ rake eponymous:templates eponymous:compound load:eponymous_templates load:eponymous_compounds
```

## Category mapping

1. [Find categories with administrative template](/structureddynamics/wikipedia-umbel/tree/master/rlp#finding-categories-with-administrative-templates)
1. [Mark administrative categories in ROD](/structureddynamics/wikipedia-umbel/tree/master/rlp#marking-administrative-categories-in-rod)
1. [Export administrative and stub categories to CSV](/structureddynamics/wikipedia-umbel/tree/master/rlp#export-administrative-categories)
1. Category parsing
  1. [Install Stanford English parser and models](/structureddynamics/wikipedia-umbel/wiki/tools#stanford-parser)
  1. [Category name cleaning](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#remove-commas-and-brackets-for-better-parsing)
  1. [Create sentences from category names](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#prepare-data-for-stanford-parser-by-adding-suffix-are-good-to-category-names)
  1. [Parse categories](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#parse-using-stanford-parser)
  1. [Merge parsing results](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#merge-parsing-results-with-category-names-in-csv)
  1. [Detect heads of categories](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#fix-plurals-using-wiktionary-data-and-find-noun-heads)
  1. [Load parsed names and heads to ROD](/structureddynamics/wikipedia-umbel/tree/master/rlp#load-category-heads-to-rod)
1. Mapping
  1. [Compute local support](https://github.com/structureddynamics/wikipedia-umbel/tree/master/category-mapping#compute-local-support) (Cyc server needed)
  1. Disambiguate using local heuristic
  1. [Export mapping](https://github.com/structureddynamics/wikipedia-umbel/tree/master/category-mapping#export-results-of-mapping)
  1. Assign types to articles

tl;dr 

* install Stanford Parser
* download Stanford models

```bash
rlp$ export RLP_DATA_PATH=/path/to/data
rlp$ export RLP_DB_PATH=/path/to/db
rlp$ export STANFORD_PARSER_PATH=/path/to/parser
rlp$ export STANFORD_MODELS_PATH=/path/to/models.jar
rlp$ export JAVA_HOME=/path/to/java
rlp$ export CYC_HOST=cyc_host # localhost by default
rlp$ export PROCESS_COUNT=3 # 5 by default
rlp$ rake administrative:all
rlp$ cd ../category-parsing
category-parsing$ bundle
category-parsing$ rake
category-parsing$ cd ../rlp
rlp$ rake load:heads
# run Cyc server
rlp$ cd ../category-mapping
category-mapping$ bundle
category-mapping$ rake mapping:local mapping:extend mapping:stats
```

[Script dependency diagram](http://equationmap.com/#ejhMWpoBA1)

## Category name patterns

TODO

## DBpedia mapping

TODO

## Direct article mapping

tl;dr

```bash
rlp$ export RLP_DATA_PATH=/path/to/data
rlp$ export RLP_DB_PATH=/path/to/db
rlp$ export CYC_HOST=cyc_host # localhost by default
rlp$ export PROCESS_COUNT=3 # 5 by default
rlp$ cd ../article-mapping
article-mapping$ bundle
article-mapping$ rake mapping:articles
```

## First sentence

TODO

## "List of X" mapping

TODO

## Type assignment

1. Select source or sources of types
1. Assign types to articles
1. Compute type partitions (Cyc server needed)
1. Select partition or type best matching the article

## Validation of results

1. Select validation dataset
1. (optional) Map reference types to Cyc terms
1. Filter type assignments for the articles in the validation dataset
1. (optional) Merge several type assignment sources
1. (optional) Resolve type assignment conflicts
1. Compute precision and recall on the dataset