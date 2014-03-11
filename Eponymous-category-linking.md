## Tickets

* [36](/structureddynamics/wikipedia-umbel/issues/36)

## Templates

The following templates:

* `Cat_main`
* `Main`

indicate a link between eponymous category and its article.

This method gave ~63k links.

## Matching names with redirects

Finding names of categories within the set of names of articles yields a large number of potential
mappings. However this simple method is not much productive, since there are many small or larger 
spelling differences between categories and articles, e.g. categories are in plural, while articles 
are not. That's why we use `find_with_redirect` method to find the potential matches. 
Still not all such links can be established blindly. The following examples are invalid links:

* Murderers - Murder
* Hardcore punk albums - Hardcore punk
* Units of Pressure - Pressure
* Horror novels - Horror fiction
* Entomologists - Entomology

This is why we employed a set of white-list heuristics, indicating that a given link should be established:

* identical names
* the category name is a suffix of the article name (e.g. List of **Polish cities**)
* the category name is a plural of the article name (with plural word at the end or inside the category name)
* the category name ends with 'people' (e.g. Slovenian people - Slovenes)

These heuristics gave **15k new links** vs 23k potential mappings for plural categories and **51k new 
links** vs 62K potential mappings for singular categories.