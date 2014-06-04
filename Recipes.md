## Wikipedia data loaded to ROD

* Install Ruby
* Download Wikipedia dumps
* Extract data from SQL files
* Load data to ROD

## Category mapping

* Discover administrative categories
* Mark administrative categories in ROD
* Parse non-administrative categories
* Detect heads of categories
* Load parsed names and heads to ROD
* Compute local support (Cyc server needed)
* Compute global support
* Export mapping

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