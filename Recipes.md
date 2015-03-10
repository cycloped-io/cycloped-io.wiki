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
rlp$ export RLP_DATA_PATH=/path/to/data
rlp$ export RLP_DB_PATH=/path/to/db
rlp$ bundle
rlp$ rake download
rlp$ cd ../sql-parser
sql-parser$ bundle
sql-parser$ rake compile
sql-parser$ rake
sql-parser$ cd ../rlp
rlp$ rake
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
1. Find semantic parents and remove cycles in the category graph
  1. [Download and run OpenCyc](https://github.com/structureddynamics/wikipedia-umbel/wiki/Tools#opencyc)
  1. [Find semantic parents](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#finding-semantic-parents)
  1. [Find semantic cycles](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#find-cycles-in-semantic-parents)
  1. [Resolve cycles manually](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#generate-description-about-cycles-in-markdown-format)
  1. [Delete cycles](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#remove-cycles-using-resolve_cyclescsv-data) and [check](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#check-if-cycles-still-exist) if do not exists for sure
  1. [Load semantic parents to ROD](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#load-semantic-parents-to-rod)
  1. [Load semantic children to ROD](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#load-semantic-children-to-rod)
1. Mapping
  1. [Compute local support](https://github.com/structureddynamics/wikipedia-umbel/tree/master/category-mapping#compute-local-support) (Cyc server needed)
  1. [Compute global support](https://github.com/structureddynamics/wikipedia-umbel/tree/master/category-mapping#compute-global-support)
  1. [Export mapping](https://github.com/structureddynamics/wikipedia-umbel/tree/master/category-mapping#export-results-of-mapping)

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
rlp$ rake administrative:all
rlp$ cd ../category-parsing
category-parsing$ rake
category-parsing$ cd ../rlp
rlp$ rake load:heads
rlp$ cd ../category-mapping
# run Cyc server
category-mapping$ rake semantic:parents semantic:cycles
# semantic_cycles.csv contains detected cycles
# create file resolve_cycles.csv with resolved cycles (consult category-mapping/data/resolve_cycles.csv)
category-mapping$ rake semantic:delete semantic:check semantic:load semantic:children
category-mapping$ rake mapping:all
```

[Script dependency diagram](http://equationmap.com/#ejhMWpoBA1)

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