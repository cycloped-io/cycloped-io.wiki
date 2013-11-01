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

**Note**: the examples show that the actual number of categories in Wikipedia might be different
due to the fact, that some categories are discarded by Wikipedia Miner as valid. However it is strange
that there are disambiguation pages among the results for articles with 0 categories (they should be
in the Disambiguation category).


### Histogram

```ruby
histogram.sort{|(k1,v1),(k2,v2)| v1 == v2 ? k1 <=> k2 : v2 <=> v1 }.
  select{|k,v| v > 10 }.each{|k,v| puts "| #{k} | #{v} |"}
```

(limited to article count > 10)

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
| 28 | 754 |
| 29 | 595 |
| 30 | 473 |
| 31 | 437 |
| 32 | 335 |
| 33 | 278 |
| 34 | 238 |
| 35 | 187 |
| 36 | 139 |
| 37 | 128 |
| 38 | 113 |
| 39 | 101 |
| 41 | 76 |
| 42 | 66 |
| 40 | 60 |
| 43 | 46 |
| 45 | 45 |
| 47 | 43 |
| 46 | 35 |
| 44 | 34 |
| 48 | 24 |
| 52 | 24 |
| 49 | 20 |
| 50 | 20 |
| 51 | 19 |
| 56 | 14 |
| 54 | 13 |
| 53 | 12 |
| 58 | 12 |
| 61 | 12 |
| 57 | 11 |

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

### Histogram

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
| 56 | 978 |
| 57 | 936 |
| 58 | 908 |
| 59 | 874 |
| 61 | 826 |
| 60 | 815 |
| 62 | 801 |
| 63 | 759 |
| 64 | 752 |
| 65 | 717 |
| 66 | 689 |
| 67 | 647 |
| 69 | 644 |
| 68 | 624 |
| 71 | 616 |
| 70 | 610 |
| 73 | 602 |
| 72 | 577 |
| 74 | 571 |
| 77 | 550 |
| 76 | 527 |
| 75 | 523 |
| 81 | 504 |
| 79 | 501 |
| 78 | 480 |
| 80 | 463 |
| 82 | 449 |
| 85 | 448 |
| 84 | 441 |
| 83 | 418 |
| 86 | 397 |
| 87 | 388 |
| 90 | 385 |
| 89 | 380 |
| 88 | 370 |
| 91 | 343 |
| 93 | 338 |
| 94 | 337 |
| 96 | 333 |
| 95 | 325 |
| 99 | 325 |
| 92 | 315 |
| 97 | 312 |
| 100 | 308 |
| 98 | 306 |
| 104 | 290 |
| 101 | 288 |
| 102 | 280 |
| 105 | 274 |
| 110 | 271 |
| 103 | 268 |
| 106 | 268 |
| 108 | 260 |
| 109 | 258 |
| 114 | 246 |
| 113 | 244 |
| 107 | 243 |
| 116 | 235 |
| 115 | 226 |
| 111 | 223 |
| 112 | 219 |
| 119 | 212 |
| 118 | 207 |
| 121 | 203 |
| 126 | 201 |
| 122 | 200 |
| 124 | 197 |
| 128 | 195 |
| 117 | 193 |
| 120 | 193 |
| 125 | 192 |
| 132 | 189 |
| 131 | 184 |
| 133 | 177 |
| 127 | 175 |
| 123 | 174 |
| 139 | 171 |
| 135 | 169 |
| 141 | 166 |
| 130 | 164 |
| 129 | 161 |
| 140 | 155 |
| 146 | 152 |
| 136 | 150 |
| 138 | 144 |
| 149 | 143 |
| 134 | 141 |
| 143 | 140 |
| 151 | 140 |
| 145 | 136 |
| 137 | 135 |
| 164 | 132 |
| 148 | 129 |
| 159 | 129 |
| 152 | 125 |
| 144 | 122 |
| 165 | 122 |
| 142 | 121 |
| 150 | 121 |
| 154 | 120 |
| 173 | 119 |
| 147 | 115 |
| 155 | 114 |
| 156 | 112 |
| 161 | 112 |
| 162 | 110 |
| 158 | 109 |
| 153 | 106 |
| 163 | 104 |
| 167 | 104 |
| 168 | 104 |
| 166 | 103 |
| 170 | 102 |
| 157 | 101 |
| 174 | 101 |

**Remarks**: 
* There are 319326 + 134466 = 453792 categories with less than 2 articles. 
  This is almost a half of the number of categories.
* These stats are quite different from [stats obtained by loading raw sql Wikipedia data](category-parsing). 
  The difference may stem from some error in Wikipedia Miner extraction algorithm.