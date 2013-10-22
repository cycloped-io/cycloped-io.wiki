The Wikipedia Miner uses Hadoop CSV to store the results of extraction. This format in probably no longer supported, but we have a Ruby library [hadoop-csv](/apohllo/hadoop-csv) facilitating access to these files.

* `articleParents.csv`
  * wikipedia_id of the article - `integer`
  * vector of:
     * wikipedia_id of categories, the article belongs to - `integer`
* `categoryParents.csv`
  * wikipedia_id of the category - `integer`
  * vector of:
     * wikipedia_id of categories, the category belongs to - `integer`
* `childArticles.csv`
  * wikipedia_id of the category - `integer`
  * vector of:
     * wikipedia_id of articles that belong to this category - `integer` 
* `childCategories.csv`
  * wikipedia_id of the category - `integer`
  * vector of:
     * wikipedia_id of categories that belong to this category - `integer`
* `label.csv`
  * the label - `string`
  * `LinkOccCount` - number of occurrences as a link
  * `LinkDocCount` - number of occurrences as a link in distinct documents (not sure)
  * `TextOccCount` - number of occurrences not as a link
  * `TextDocCount` - number of occurrences not as a link in distinct documents (not sure)
  * `SensesById` - vector of:
     * wikipedia_id of a linked article - `integer`
     * `LinkOccCount` - number of occurrences as a link to that article
     * `LinkDocCount` number of occurrences as a link to that article in distinct documents (not sure)
     * `FromTitle` - if label matches title of linked article (case disambiguation)? - `boolean`
     * `FromRedirect` - if there is a redirect that associates this label with the article (case redirect)? - `boolean`
* `page.csv`
  * wikipdia_id of the page - `integer`
  * canonical label of the page - `string`
  * page type - `integer`
     * 0 - article
     * 1 - category
     * 2 - redirect
     * 3 - disambiguation
     * 4 - template
  * page category depth running from root category - `integer` 
* `pageLabel.csv`
  * wikipedia_id of the article - `integer`
  * vector of structures:
     * label used to link the article in Wikipedia - `string`
     * `LinkOccCount` - number of occurrences of the label - `integer`
     * `LinkDocCount` - number of occurrences of the label in distinct articles - `integer`
     * `FromTitle` -  if label matches title of article - `boolean`
     * `FromRedirect` - if there is a redirect that associates this label with the article - `boolean`
     * `IsPrimary` - if the article is the primary, most common sense for the given label ? - `boolean`
* `pageLinkIn.csv`
  * wikipedia_id of the page - `integer`
  * vector of:
     * structures of:
         * wikipedia_id of the linking page - `integer`
         * vector of:
              * offset of the link - `integer` (needs clarification)
* `pageLinkOut.csv`
  * wikipedia_id of the page - `integer`
  * vector of:
     * structures of:
         * wikipedia_id of the linked page - `integer`
         * vector of:
              * offset of the link - `integer` (needs clarification)
* `redirectSourcesByTarget.csv`
  * wikipedia_id of the article (target) - `integer`
  * vector of:
     * wikipedia_id of the redirect page - `integer`
* `redirectTargetsBySource.csv`
  * wikipedia_id of the redirect - `integer`
  * wikipedia_id of the article (target) - `integer`
* `sentenceSplits.csv` (probably)
  * wikipedia_id of the article
  * vector of:
     * offset of a sentence boundary - `integer`
* `translations.csv`
  * wikipedia_id of the article
  * vector of pairs:
     * language code - `string`
     * translation - `string`