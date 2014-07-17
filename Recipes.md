## Wikipedia data loaded to ROD

* [Install Ruby](/structureddynamics/wikipedia-umbel/wiki/Tools#wiki-ruby-programming-language)
* [Download Wikipedia dumps](/structureddynamics/wikipedia-umbel/tree/master/rlp#download)
* [Compile content_offset script](/structureddynamics/wikipedia-umbel/tree/master/sql-parser#ragel)
* [Extract data from SQL files](/structureddynamics/wikipedia-umbel/tree/master/sql-parser#scripts)
* [Install Berkeley DB](/structureddynamics/wikipedia-umbel/wiki/Tools#berkeley-db)
* [Load data to ROD](/structureddynamics/wikipedia-umbel/tree/master/rlp#loading)

[Script dependency graph](http://equationmap.com/#hBI4KuJMgw)

tl;dr

* install Ruby
* install Berkeley DB

```bash
rlp$ export RLP_DATA_PATH=/path/to/data
rlp$ export RLP_DB_PATH=/path/to/db
rlp$ rake download
rlp$ cd ../sql-parser
sql-parser$ rake compile
sql-parser$ rake
sql-parser$ cd ../rlp
rlp$ rake
```

## Category mapping

* [Find categories with administrative template](/structureddynamics/wikipedia-umbel/tree/master/rlp#finding-categories-with-administrative-templates)
* [Mark administrative categories in ROD](/structureddynamics/wikipedia-umbel/tree/master/rlp#marking-administrative-categories-in-rod)
* [Export administrative and stub categories to CSV](/structureddynamics/wikipedia-umbel/tree/master/rlp#export-administrative-categories)
* Category parsing
  * [Install Stanford English parser](/structureddynamics/wikipedia-umbel/wiki/tools#stanford-parser)
  * [Category name cleaning](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#remove-commas-and-brackets-for-better-parsing)
  * [Create sentences from category names](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#prepare-data-for-stanford-parser-by-adding-suffix-are-good-to-category-names)
  * [Parse categories](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#parse-using-stanford-parser)
  * [Merge parsing results](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#merge-parsing-results-with-category-names-in-csv)
  * [Detect heads of categories](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#fix-plurals-using-wiktionary-data-and-find-noun-heads)
  * [Load parsed names and heads to ROD](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/README.md#load-data-to-rod)
* [Find semantic parents and resolve them](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#semantic-parents-and-cycle-resolution)
  * [Download and run OpenCyc](https://github.com/structureddynamics/wikipedia-umbel/wiki/Tools#opencyc)
  * [Find semantic parents](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#finding-semantic-parents)
  * [Find semantic cycles](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#find-cycles-in-semantic-parents)
  * [Resolve cycles manually](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#generate-description-about-cycles-in-markdown-format)
  * [Delete cycles](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#remove-cycles-using-resolve_cyclescsv-data) and [check](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#check-if-cycles-still-exist) if do not exists for sure
  * [Load semantic parents to ROD](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#load-semantic-parents-to-rod)
  * [Load semantic children to ROD](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/Readme.md#load-semantic-children-to-rod)
* Mapping
  * Compute local support (Cyc server needed)
  * Compute global support
  * Export mapping

tl;dr 

* install Stanford Parser

```bash
rlp$ export RLP_DATA_PATH=/path/to/data
rlp$ export RLP_DB_PATH=/path/to/db
rlp$ export STANFORD_PARSER_PATH=/path/to/parser
rlp$ rake administrative:all
rlp$ cd ../category-parsing
category-parsing$ rake
# run Cyc server
category-parsing$ cd ../category-mapping
category-mapping$ rake semantic:parents semantic:cycles
# semantic_cycles.csv contains detected cycles
# create file resolve_cycles.csv with resolved cycles (consult category-mapping/data/resolve_cycles.csv)
category-mapping$ rake semantic:delete semantic:check semantic:load semantic:children
```

[Script dependency diagram](http://equationmap.com/#ejhMWpoBA1)

## Type assignment

* Select source or sources of types
* Assign types to articles
* Compute type partitions (Cyc server needed)
* Select partition or type best matching the article

## Validation of results

* Select validation dataset
* (optional) Map reference types to Cyc terms
* Filter type assignments for the articles in the validation dataset
* (optional) Merge several type assignment sources
* (optional) Resolve type assignment conflicts
* Compute precision and recall on the dataset