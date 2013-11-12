These stats were computer for the data extracted by [Wikipedia Miner](Wikipedia miner summary files)

## Number of articles

Rod query:

```ruby
Concept.count
Redirect.count
Category.count
```

| article type | count |
|--------------|-------|
| regular article | 4237308 |
| redirect | 6107677 |
| category | 1062752 |
| disambiguation page | ? |
| template | ? |

## Number of categories per article

```ruby
histogram = Concept.inject(Hash.new(0)){|h,c| h[c.categories.count] += 1; h }
```

### Mean = 3.96

```ruby
histogram.inject(0){|s,(k,v)| s + k * v } / Concept.count.to_f
```

### Median = 3

```ruby
histogram.sort_by{|k,v| k }.inject(0){|s,(k,v)| break k if(s + v > Concept.count / 2); s + v}
```

### Samples

```ruby
Concept.inject([]){|s,c| break s if s.size == 5; s + (c.categories.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/#{c.name.sub(" ","_")})"}
```

#### With 0 categories

 * [Arthur Wellesley](http://en.wikipedia.org/wiki/Arthur_Wellesley)
 * [Au](http://en.wikipedia.org/wiki/Au)
 * [Ansbach](http://en.wikipedia.org/wiki/Ansbach)
 * [Bangor](http://en.wikipedia.org/wiki/Bangor)
 * [Buffalo](http://en.wikipedia.org/wiki/Buffalo)

#### With 1 category

 * [Agricultural science](http://en.wikipedia.org/wiki/Agricultural_science)
 * [Affirming the consequent](http://en.wikipedia.org/wiki/Affirming_the consequent)
 * [Adventure](http://en.wikipedia.org/wiki/Adventure)
 * [Politics of Angola](http://en.wikipedia.org/wiki/Politics_of Angola)
 * [Absolute value](http://en.wikipedia.org/wiki/Absolute_value)

#### With 2 categories

 * [Alchemy](http://en.wikipedia.org/wiki/Alchemy)
 * [List of anthropologists](http://en.wikipedia.org/wiki/List_of anthropologists)
 * [Analog Brothers](http://en.wikipedia.org/wiki/Analog_Brothers)
 * [April 15](http://en.wikipedia.org/wiki/April_15)
 * [Abscess](http://en.wikipedia.org/wiki/Abscess)

**Ramarks**: 
* The examples show that the actual number of categories in Wikipedia might be different
  due to the fact, that some categories are discarded by Wikipedia Miner as valid. However it is strange
  that there are disambiguation pages among the results for articles with 0 categories (they should be
  in the Disambiguation category).
* Also some of the category assignments that are shown in Wikipedia are produced (probably) 
  by templates (e.g. Amsbach, which is in category of "Towns in Bavaria" but doesn't 
  have this information stated directly in the source).
* **Resolved**: the difference between the number of categories to article mappings (and all others)
  between Wikipedia Miner and Wikipedia real pages are due to the fact, that some of the assignments are 
  provided solely on the basis of Wikipedia templates. We have to check if the sql with categories
  and articles include the mappings or not. I.e. we have to establish this relationship in other way
  since some of the assignments are semantic (e.g. Towns in Bavaria!)


### Histogram

```ruby
histogram.sort{|(k1,v1),(k2,v2)| v1 == v2 ? k1 <=> k2 : v2 <=> v1 }.
  select{|k,v| v > 10 }.each{|k,v| puts "| #{k} | #{v} |"}
```

(limited to article count > 1000)

| categories count | article count |
|------------------|---------------|
| **1** | **863259** |
| 2 | 753383 |
| 3 | 615969 |
| 4 | 463224 |
| 5 | 354215 |
| 6 | 260335 |
| **0** | **197990** |
| 7 | 190159 |
| 8 | 138280 |
| 9 | 100514 |
| 10 | 73093 |
| 11 | 53056 |
| 12 | 39712 |
| 13 | 30225 |
| 14 | 22679 |
| 15 | 17366 |
| 16 | 13508 |
| 17 | 10401 |
| 18 | 8336 |
| 19 | 6500 |
| 20 | 5097 |
| 21 | 3947 |
| 22 | 3197 |
| 23 | 2475 |
| 24 | 1892 |
| 25 | 1516 |
| 26 | 1250 |
| 27 | 1046 |

**Remarks**: 
* there are 863259 + 197990 = 1061249 articles with less than 2 categories. This is almost a 
  quarter of the number of articles.

## Number of articles per category

```ruby
histogram = Category.inject(Hash.new(0)){|h,c| h[c.concepts.count] += 1; h }
```

### Mean = 15.8

### Median = 2

### Samples

```ruby
Category.inject([]){|s,c| break s if s.size == 5; s + (c.articles.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/Category:#{c.name.sub(" ","_")})"}
```

#### With 0 articles

 * [Writers](http://en.wikipedia.org/wiki/Category:Writers)
 * [Snooker players](http://en.wikipedia.org/wiki/Category:Snooker_players)
 * [Australian politicians by party](http://en.wikipedia.org/wiki/Category:Australian_politicians by party)
 * [Internet standards](http://en.wikipedia.org/wiki/Category:Internet_standards)
 * [Ceremonial heads of state](http://en.wikipedia.org/wiki/Category:Ceremonial_heads of state)

#### With 1 articles

 * [Techno-thrillers](http://en.wikipedia.org/wiki/Category:Techno-thrillers)
 * [Writers by genre](http://en.wikipedia.org/wiki/Category:Writers_by genre)
 * [World War II jet aircraft](http://en.wikipedia.org/wiki/Category:World_War II jet aircraft)
 * [New Brunswick](http://en.wikipedia.org/wiki/Category:New_Brunswick)
 * [Thracian goddesses](http://en.wikipedia.org/wiki/Category:Thracian_goddesses)

#### With 2 articles

 * [Barbados](http://en.wikipedia.org/wiki/Category:Barbados)
 * [Saint Lucia](http://en.wikipedia.org/wiki/Category:Saint_Lucia)
 * [Short story writers](http://en.wikipedia.org/wiki/Category:Short_story writers)
 * [Cambodia](http://en.wikipedia.org/wiki/Category:Cambodia)
 * [American Civil War](http://en.wikipedia.org/wiki/Category:American_Civil War)

**Remarks:** 
* if a category has small number of articles, it doesn't mean that it is empty - it might be a broad
  category with many sub-categories
* some categories with 0 pages are redirect categories

### Histogram

(limited to number of categories > 1000)

| number of articles | number of categories |
|--------------------|----------------------|
| **0** | **319326** |
| **1** | **134466** |        
| 2 | 87183 |
| 3 | 65398 |
| 4 | 51383 |
| 5 | 41137 |
| 6 | 33516 |
| 7 | 28213 |
| 8 | 24097 |
| 9 | 21321 |
| 10 | 18267 |
| 11 | 16029 |
| 12 | 14211 |
| 13 | 12487 |
| 14 | 11359 |
| 15 | 10102 |
| 16 | 9192 |
| 17 | 8349 |
| 18 | 7518 |
| 19 | 6969 |
| 20 | 6440 |
| 21 | 5991 |
| 22 | 5288 |
| 23 | 5210 |
| 24 | 4759 |
| 25 | 4297 |
| 26 | 4113 |
| 27 | 3739 |
| 28 | 3497 |
| 29 | 3352 |
| 30 | 3139 |
| 31 | 2939 |
| 32 | 2841 |
| 33 | 2569 |
| 34 | 2458 |
| 35 | 2438 |
| 36 | 2235 |
| 37 | 2203 |
| 38 | 2037 |
| 39 | 1995 |
| 40 | 1881 |
| 41 | 1792 |
| 42 | 1640 |
| 44 | 1608 |
| 43 | 1597 |
| 45 | 1443 |
| 46 | 1397 |
| 47 | 1346 |
| 48 | 1269 |
| 50 | 1220 |
| 51 | 1216 |
| 49 | 1205 |
| 52 | 1166 |
| 55 | 1051 |
| 53 | 1043 |
| 54 | 1021 |

**Remarks**: 
* There are 319326 + 134466 = 453792 categories with less than 2 articles. 
  This is almost a half of the number of categories. 
* These stats are quite different from [stats obtained by loading raw sql 
  Wikipedia data](category-parsing). 
  The difference may stem from some error/feature of Wikipedia Miner extraction algorithm.
  As it is shown in article examples, not all categories are registered (e.g. disambiguation categories).
  So probably WM discards/do not process articles/categories with "stub", "year" and similar names.

## Number of children (child categories) per category

```ruby
histogram = Category.inject(Hash.new(0)){|h,c| h[c.children.count] += 1; h }
```

### Mean = 1.96

### Median = 0 

### Samples

```ruby
Category.inject([]){|s,c| break s if s.size == 5; s + (c.children.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/Category:#{c.name.sub(" ","_")})"}
```

#### With 0 children

 * [Rammstein albums](http://en.wikipedia.org/wiki/Category:Rammstein_albums)
 * [Southwest Asian countries](http://en.wikipedia.org/wiki/Category:Southwest_Asian countries)
 * [Keyboard percussion](http://en.wikipedia.org/wiki/Category:Keyboard_percussion)
 * [Aminoglycoside antibiotics](http://en.wikipedia.org/wiki/Category:Aminoglycoside_antibiotics)
 * [Cephalosporin antibiotics](http://en.wikipedia.org/wiki/Category:Cephalosporin_antibiotics)

#### With 1 child

 * [Discworld games](http://en.wikipedia.org/wiki/Category:Discworld_games)
 * [Chess games](http://en.wikipedia.org/wiki/Category:Chess_games)
 * [Soundgarden albums](http://en.wikipedia.org/wiki/Category:Soundgarden_albums)
 * [Star Trek politics](http://en.wikipedia.org/wiki/Category:Star_Trek politics)
 * [Macrolide antibiotics](http://en.wikipedia.org/wiki/Category:Macrolide_antibiotics)

#### With 2 children

 * [Multi-dimensional geometry](http://en.wikipedia.org/wiki/Category:Multi-dimensional_geometry)
 * [Swedish monarchs](http://en.wikipedia.org/wiki/Category:Swedish_monarchs)
 * [Crass](http://en.wikipedia.org/wiki/Category:Crass)
 * [Egyptian gods](http://en.wikipedia.org/wiki/Category:Egyptian_gods)
 * [Solar deities](http://en.wikipedia.org/wiki/Category:Solar_deities)

### Histogram

**Remarks:** 

* categories with only a few children are contents categories that are at the bottom of the 
  category tree

(limited to number of categories > 1000)

| number of children | number of categories |
|--------------------|----------------------|
| **0** | **681790** |
| **1** | **137919** |
| 2 | 73093 |
| 3 | 41431 |
| 4 | 26387 |
| 5 | 19384 |
| 6 | 13889 |
| 7 | 9743 |
| 8 | 7579 |
| 9 | 6312 |
| 10 | 6196 |
| 11 | 4386 |
| 12 | 3559 |
| 13 | 3055 |
| 14 | 2600 |
| 15 | 2254 |
| 16 | 2012 |
| 17 | 1617 |
| 18 | 1478 |
| 19 | 1340 |
| 20 | 1123 |
| 21 | 1068 |

## Number of parents (parent categories) per category

```ruby
histogram = Category.inject(Hash.new(0)){|h,c| h[c.parents.count] += 1; h }
```

### Mean = 1.96

### Median = 2

### Samples

```ruby
Category.inject([]){|s,c| break s if s.size == 5; s + (c.parents.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/Category:#{c.name.sub(" ","_")})"}
```

#### With 0 parents

 * [2000 albums](http://en.wikipedia.org/wiki/Category:2000_albums)
 * [1995 albums](http://en.wikipedia.org/wiki/Category:1995_albums)
 * [Smashing Pumpkins albums](http://en.wikipedia.org/wiki/Category:Smashing_Pumpkins albums)
 * [1989 albums](http://en.wikipedia.org/wiki/Category:1989_albums)
 * [Tohoku region](http://en.wikipedia.org/wiki/Category:Tohoku_region)

#### With 1 parent

 * [1986 albums](http://en.wikipedia.org/wiki/Category:1986_albums)
 * [Crass](http://en.wikipedia.org/wiki/Category:Crass)
 * [Artists](http://en.wikipedia.org/wiki/Category:Artists)
 * [Set theory](http://en.wikipedia.org/wiki/Category:Set_theory)
 * [Ramsey theory](http://en.wikipedia.org/wiki/Category:Ramsey_theory)

#### With 2 parents

 * [1984](http://en.wikipedia.org/wiki/Category:1984)
 * [World War II ships](http://en.wikipedia.org/wiki/Category:World_War II ships)
 * [Primal Scream albums](http://en.wikipedia.org/wiki/Category:Primal_Scream albums)
 * [Albums by year](http://en.wikipedia.org/wiki/Category:Albums_by year)
 * [Popular music](http://en.wikipedia.org/wiki/Category:Popular_music)

**Remarks:** 
* once again, categories with 0 parents are usually categories with rejected parents (years and similar)
* some of the categories with 0 parents are redirects (although they belong to **hidden** categories)
* there are small differences between the extracted assignments and actual Wikipedia assignments

### Histogram

(limited to number of categories > 100)

| number of children | number of categories |
|----|----|
| 2 | 378386 |
| 3 | 225544 |
| **1** | **200721** |
| **0** | **160260** |
| 4 | 65754 |
| 5 | 20624 |
| 6 | 5973 |
| 7 | 2513 |
| 8 | 1173 |
| 9 | 590 |
| 10 | 382 |
| 11 | 247 |
| 12 | 142 |

## Number of articles per category (for cats with 0 children)

```ruby
histogram = Category.inject(Hash.new(0)){|h,c| h[c.concepts.count] += 1 if c.children.count == 0; h }
```

### Mean = 12.05

```ruby
histogram.inject(0){|s,(k,v)| s + k * v } / histogram.inject(0){|s,(k,v)| s + v }.to_f
```

### Median = 2

```ruby
half = histogram.inject(0){|s,(k,v)| s + v }.to_f / 2
histogram.sort_by{|k,v| k }.inject(0){|s,(k,v)| break k if(s + v > half); s + v}
```

### Samples

```ruby
Category.inject([]){|s,c| break s if s.size == 5; s + (c.children.count == 0 && c.concepts.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/Category:#{c.name.sub(" ","_")})"}
```

#### With 0 articles and 0 children

 * [Smashing Pumpkins albums](http://en.wikipedia.org/wiki/Category:Smashing_Pumpkins albums)
 * [Transportation](http://en.wikipedia.org/wiki/Category:Transportation)
 * [GNU project software](http://en.wikipedia.org/wiki/Category:GNU_project software)
 * [Star Trek novels](http://en.wikipedia.org/wiki/Category:Star_Trek novels)
 * [Maya mythology](http://en.wikipedia.org/wiki/Category:Maya_mythology)

#### With 1 article and 0 children

 * [EC 1.9.3](http://en.wikipedia.org/wiki/Category:EC_1.9.3)
 * [World War II Italian experimental aircraft](http://en.wikipedia.org/wiki/Category:World_War II Italian experimental aircraft)
 * [International civil aircraft](http://en.wikipedia.org/wiki/Category:International_civil aircraft)
 * [German military transport aircraft](http://en.wikipedia.org/wiki/Category:German_military transport aircraft)
 * [International fighter aircraft](http://en.wikipedia.org/wiki/Category:International_fighter aircraft)
 
#### With 2 articles and 0 children

 * [Smithing goddesses](http://en.wikipedia.org/wiki/Category:Smithing_goddesses)
 * [The Avalanches albums](http://en.wikipedia.org/wiki/Category:The_Avalanches albums)
 * [Middle-earth swords](http://en.wikipedia.org/wiki/Category:Middle-earth_swords)
 * [Lists of state leaders by year](http://en.wikipedia.org/wiki/Category:Lists_of state leaders by year)
 * [1940 Summer Olympics](http://en.wikipedia.org/wiki/Category:1940_Summer Olympics)

**Remarks**:
* categories with 0 children and 0 articles are redirect categories, belonging to "Wikipedia soft 
  redirected categories"
* Some categories with a few of articles are marked for deletion - they belong to category "Categories 
  for deletion"
* On the other hand, some are wrongly classified as categories with 0 children - some of the children
  are discarded by WM (probably those with year/number in their name)
* Yet another group are categories with links to article sections - they contain many entries, but most of
  them have #something suffix

