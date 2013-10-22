The Wikipedia Miner uses Hadoop CSV to store the results of extraction. This format in probably no longer supported, but we have a Ruby library [hadoop-csv](/apohllo/hadoop-csv) facilitating access to these files.

* `pageLabel.csv`
  * wikipedia_id of the article - integer
  * vector of structures:
     * label used to link the article in Wikipedia - `string`
     * number of occurrences of the label - `integer`
     * number of occurrences of the label in distinct articles - `integer`
     * ? - `boolean`
     * ? - `boolean`
     * ? - `boolean`
* `redirectSourcesByTarget.csv`
  * wikipedia_id of the article (target) - integer
  * vector of integers:
     * wikipedia_id of the redirect page
* `redirectTargetsBySource.csv`
  * wikipedia_id of the redirect
  * wikipedia_id of the article (target)
* `sentenceSplits.csv` (probably)
  * wikipedia_id of the article
     * vector of integers:
     * offset of a sentence boundary
* `translations.csv`
  * wikipedia_id of the article
  * vector of pairs:
     * language code - `string`
     * translation - `string`