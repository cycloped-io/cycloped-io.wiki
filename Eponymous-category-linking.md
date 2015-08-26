## Tickets

* [36](/structureddynamics/wikipedia-umbel/issues/36)

## Templates

The following templates:

* `Cat_main`
* `Main`

indicate a link between eponymous category and its article.

This method gave **~63k links**.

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

Results

| Year.Month | Potential | Exported |
|------------|----------:|---------:|
| 2013.10    |  73k      | 53k      |
| 2015.03    | 147k      | 112k     |


## Source code

In order to find the eponymous links using templates one has to:
* export categories with **Cat_main** template to a separate file (simple grep on templates.csv in enough)
* [export values of **Cat_main** template to a separate file](/structureddynamics/wikipedia-umbel/blob/master/rlp/utils/categories/export_eponymous.rb)
* [load the links to Rod database](/structureddynamics/wikipedia-umbel/blob/master/rlp/utils/load/eponymous.rb)

In order to find the eponymous links using name matching one has to:
* [find entity names in category names](/structureddynamics/wikipedia-umbel/blob/master/compound-categories/utils/find_entities_in_category_names.rb)
* [export eponymous matches to different file](/structureddynamics/wikipedia-umbel/blob/master/compound-categories/utils/export_eponymous_categories.rb)
* [filter and convert the extracted names to common format](/structureddynamics/wikipedia-umbel/blob/master/compound-categories/utils/convert_eponymous.rb)
* [load the links to Rod database](/structureddynamics/wikipedia-umbel/blob/master/rlp/utils/load/eponymous.rb)

## Results

There are **133059 eponymous categories** in total (that number only covers non-administrative 
categories with plural and singular heads).

That number can be determined in Rod console as follows:

```ruby
count = 0
Category.each{|cat| count += 1 unless cat.eponymous_concepts.empty? }
puts count
```