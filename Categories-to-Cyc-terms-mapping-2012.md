The mapping was established via the following methods:
* direct mapping between category and term - this is generated automatically and **validated** manually for the top semantic and topic categories. So far:
 * 2027 semantic categories (out of 3541) were manually mapped (semantic_category_mapping_cyc_ids.csv)
 * 1030 topic categories (out of 2144) were manually mapped, these are mostly names of geographic locations
* mapping via parent semantic category - if semantic parent is established and has Cyc term attached, the category is a specialization of the Cyc term
 * there are 259K such categories (out of 322K)
* mapping via equivalent article - if the article is connected with Cyc terms, the category should "be the same", so it should have the same categorization
 * 38K has an infobox attached (37,8K with a kind mapped to a Cyc term)
 * 11K with direct Cyc synonym
 * 16,7K with a Cyc term inferred from the definition
 * 53K any of the above