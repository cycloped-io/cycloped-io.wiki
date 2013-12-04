## Address

http://dumps.wikimedia.org

E.g. http://dumps.wikimedia.org/enwiki/20131001/

## SQL-schema

Important SQL files:

* abstract.xml - article abstracts
* langlinks.sql.gz - interlingual links
  * `ll_from` - the id of the linking page (source) `int`
  * `ll_lang` - the name of the  linked language `string`
  * `ll_title` - the name of the linked page `string`
* redirect.sql.gz - redirect targets
* page.sql.gz - articles
  * `page_id` - the id of the page `int`
  * `page_namespace` - the namespace of the page `int` - [list of Wikipedia namespaces](http://en.wikipedia.org/wiki/Wikipedia%3ANamespace)
  * `page_title` - the page title `string`
  * `page_restrictions` - page sestrictions `tinyblob`
  * `page_counter` - ? `int`
  * `page_is_redirect` - indicates if the page is a redirect `int`
  * `page_is_new` - indicates if the page was recently created `int`
  * `page_random` - random value associated with the page `float`
  * `page_touched` - last modification time `timestamp`
  * `page_latest` - ? `int`
  * `page_len` - the length of the page `int`
* category.sql.gz - categories
* templatelinks.sql.gz - page template usage
  * `tl_from` - id of the described page `int`
  * `tl_namespace` - id of the page namespace `int`
  * `tl_title` - name of the template `string`
* categorylinks.sql.gz - article and subcategory assignment to categories
  * `cl_from` - id of the described page `int`
  * `cl_to` - name of the target page `string`
  * `cl_sortkey` - name of the described page `string`
  * `cl_timestamp` - link creation time `timestamp`
  * `cl_sortkey_prefix` - sort-key prefix `string`
  * `cl_collation` - ? `string`
  * `cl_type` - type of link `enum('page','subcat','file')`
* pagelinks.sql.gz - links between pages
* sitestats.sql.gz - statistics

## Extraction results

The structure of these files are based on [Hadoop-CSV dumps](Wikipedia-miner-summary-files) 
produced by Wikipedia miner, but converted to plain CSV format.

* [articleParents.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/articleParents.csv.gz)
* [categoryParents.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/categoryParents.csv.gz)
* [childArticles.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/childArticles.csv.gz)
* [childCategories.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/childCategories.csv.gz)
* [templates.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/templates.csv.gz)
* [translations.csv](http://klon.wzks.uj.edu.pl/wiki-types/dumps/translations.csv.gz)