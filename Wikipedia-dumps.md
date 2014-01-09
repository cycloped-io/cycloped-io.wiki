## Address

http://dumps.wikimedia.org

E.g. http://dumps.wikimedia.org/enwiki/20131001/

## SQL-schema

Important SQL files:

* abstract.xml - article abstracts
  * many parsing errors, these data are *not processed*
* langlinks.sql.gz - interlingual links
  * `ll_from` - the id of the linking page (source) `int`
  * `ll_lang` - the name of the  linked language `string`
  * `ll_title` - the name of the linked page `string`
* redirect.sql.gz - redirect targets
  * check issue [19](/structureddynamics/wikipedia-umbel/issues/19)
  * `rd_from` - the id of the redirect page `int`* 
  * `rd_namespace` - the namespace of the redirect `int`
  * `rd_title` - the title of the redirect `string`
  * `rd_interwiki` - ? `string`
  * `rd_fragment` - ? `string`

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
  * check issue [16](/structureddynamics/wikipedia-umbel/issues/16)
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
  * compare with Wikipedia Miner results [18](/structureddynamics/wikipedia-umbel/issues/18)
* sitestats.sql.gz - statistics