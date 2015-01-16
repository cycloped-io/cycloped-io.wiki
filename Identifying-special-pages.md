We identify special pages, e.g. lists, disambiguation pages, that are excluded from the classification.
On the other hand the excluded pages are an important source of classification information.

## Lists

Task: [Identify Wikipedia list pages](https://github.com/structureddynamics/wikipedia-umbel/issues/46)

We mark articles as lists when:
* <strike>they belong to categories with a name matching `(^L|\bl)ists\b`</strike> - it gives a lot of false positives out of about 30k articles
* their name matches `(^L|\bl)ist of\b`

### Results

```bash
rlp$ ruby utils/special_pages/identify_lists.rb -o list_pages.csv
```

**82681** articles are identified as [lists](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/list_pages.csv).

### Problems

http://ceur-ws.org/Vol-1064/Paulheim_Extending_DBpedia.pdf claims to find 586k lists. They used: http://en.wikipedia.org/w/index.php?title=Special:Search&limit=500&offset=0&ns0=1&search=%22^list+of%22 This includes redirects and among them regular articles with some lists in body.


33k articles do not have `list` in name. There are positives and negatives, e.g.:
* _Alexander Graham Bell_ is in category _Incomplete lists from June 2009_ (this was fixed in the current
  Wikipedia).
* _Artist_ is in category _Arts-related lists_
* _Antipope_ contains list in one sections and therefore is in list category
* _John Keats_ is in category _Literature lists_ (this was fixed in the current
  Wikipedia)
* _Moscow_ is in category _Incomplete lists from July 2010_ (this was fixed in the current
  Wikipedia)

<strike>So far we mark all of them as lists. However some disambiguation pages are marked as lists, so the next set should have higher priority.</strike>

## Disambiguation pages

Task: [Identify Wikipedia disambiguation pages](https://github.com/structureddynamics/wikipedia-umbel/issues/49)

We mark articles as disambiguation pages when:
* they belong to category _All disambiguation pages_

### Results

```bash
rlp$ ruby utils/special_pages/identify_disambiguation_pages.rb -o disambiguation_pages.csv
```

[Disambiguation pages](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/disambiguation_pages.csv).

Disambiguation pages from category "All disambiguation pages": **196648**

Disambiguation pages from other categories with "disambiguation pages" in name: **41**

## Indexes, outlines, glossaries and data pages

Task: [Identify index pages](https://github.com/structureddynamics/wikipedia-umbel/issues/64), [Identify data pages](https://github.com/structureddynamics/wikipedia-umbel/issues/65)

We mark articles when:
* they belong to categories with a name matching `^(Indexes|Outlines|Glossaries) of\b` 
* its name matches `^(Index of .* (articles|games)|Outline of|Glossary of)\b`
* its name matches `\(data page\)`

### Results

```bash
rlp$ ruby utils/special_pages/identify_indexes.rb -o indexes_outlines_glossaries_data.csv
```

**1704** pages are identified as [indexes, outlines, glossaries or data pages](https://github.com/structureddynamics/wikipedia-umbel/blob/master/rlp/data/special_pages/indexes_outlines_glossaries_data.csv).


## Summary

The results are summarized at the [results page](Special-Wikipedia-pages-2014)