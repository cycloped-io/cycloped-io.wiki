## Black-listed categories

From Ponzetto & Strube:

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

plus:

* sockpuppets
* wiki - universal match
* redirects
* reviews
* navigation
* list
* images
* maintenance
* translation
* disambig
* links
* references

From SD work:

* see [admin.csv file](structureddynamics/wikipedia-umbel/blob/master/SD-UMBEL-Wikipedia-Mappings/2-Clean/Files/admin.txt) - manually produced file, not up-to-date

Administratice categories:

* see [description](http://en.wikipedia.org/wiki/Wikipedia:PROJCATS#Non-article_and_maintenance_categories) on Wikipedia

The *Wikipedia administration* category have only a small set of child categories (around 80) and only a bit
larger set of grand-children (around 1000). On the other hand grand-grand children contain categories that
should not be black listed (see [results](rejected-category-statistics-2013) for examples).
Thus we used the *Wikipedia administration* category only to extend our list of black-listed words.

## Name transformation

* remove part of the name that goes after a comma, e.g. Music bands in X, Illinois - this poses hard 
  problem for most of the parsers