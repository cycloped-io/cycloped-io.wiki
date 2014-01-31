### Tasks

* [Filter out administrative categories](/structureddynamics/wikipedia-umbel/issues/15)

### Approaches

There are at least 3 means in Wikipedia, that indicate administrative categories:

* [Wikipedia administration](http://en.wikipedia.org/wiki/Category:Wikipedia_administration) category
* [Wikipedia categories](http://en.wikipedia.org/wiki/Category:Wikipedia_categories) category
* [Wikipedia category](http://en.wikipedia.org/wiki/Template:Wikipedia_category) template

To filter out the administrative categories we [use 3 methods](/structureddynamics/wikipedia-umbel/tree/master/rlp/utils/categories/mark_administrative.rb):

* name pattern blacklist
* removal of categories up-to grand-children of administrative/wikipedia categories
* removal of categories including the "Wikipedia category" template

The first stage allows for removing many categories that have only administrative function, e.g.
containing "wiki" string. The second allows to directly get rid of contents of administrative categories.
However we have to stop the processing on grand-children, since the following levels contain valid 
(semantic and topic) categories. The last method allows to remove some categories that don't belong to
the administrative categories neither contain a suspected word.

The [rlp/utils/categories/mark_administrative.rb](/structureddynamics/wikipedia-umbel/blob/master/rlp/utils/categories/mark_administrative.rb) script is used to find the administrative categories.


### Black-listed words

The lists of blacklisted words are split into three groups:
* [universal match](/structureddynamics/wikipedia-umbel/blob/master/rlp/data/categories/universal_match.txt)
* [prefix match](/structureddynamics/wikipedia-umbel/blob/master/rlp/data/categories/prefix_match.txt)
* [strict match](/structureddynamics/wikipedia-umbel/blob/master/rlp/data/categories/strict_match.txt)

They are combined into one regular expression and all categories are marked in one pass. 
The lists contain regular expressions which are wrapped into appropriate markers (e.g. `\b`).

These lists were produced using the following data

#### Ponzetto & Strube

* wikipedia
* wikiprojects
* lists
* mediawiki
* template
* user
* portal
* categories
* articles
* pages

#### Our recent findings

* sockpuppets
* wiki - universal match
* redirects
* navigational boxes
* images
* disambig

#### SD previous work

* [admin.csv](/structureddynamics/wikipedia-umbel/blob/master/SD-UMBEL-Wikipedia-Mappings/2-Clean/Files/admin.txt) - manually produced black list of names
* [cat_admin.csv](/structureddynamics/wikipedia-umbel/blob/master/SD-UMBEL-Wikipedia-Mappings/2-Clean/Files/cat_admin.csv) - list of detected admin categories

When confronted with our present approach, there were only **195 categories** that were **previously** 
marked as administrative
but not marked by our current algorithm. This number excludes **defunct** categories, since they
convey meaning and many articles would be orphaned if that word was included. What is more
some of the previously blacklisted categories (e.g. User interface builders, Translation associations)
were valid categories.

### Wikipedia administrative categories

Children and grand-children (with some [exceptions](/structureddynamics/wikipedia-umbel/blob/master/rlp/data/categories/whitelist.txt)) of the following categories:
* Wikipedia administration
* Wikipedia categories 

are marked as administrative. Grand-grand children are usually not administrative, so they are not
marked. It is assumed that the grand-grand children will be rejected by the word blacklist.

### Wikipedia administrative template

All categories including template *Wikipedia administration* are marked as administrative categories.

### Statistics

The [detailed statistics](rejected-category-statistics-2013) are presented on a separate wiki page.

### Download results

* [administrative categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/administrative.csv.gz)
* [stub categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/stubs.csv.gz)