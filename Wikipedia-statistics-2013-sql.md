These statistics are computed for the data extracted from the [Wikipedia SQL dumps](wikipedia-dumps).

## Number of articles

Rod query:

```ruby
Concept.count
Redirect.count
Category.count
```

| article type | count |
|--------------|-------|
| regular article | 4366636 |
| redirect | 6209480 |
| category | 1062632 |
| disambiguation page | ? |
| template | ? |

## Number of categories per article

```ruby
histogram = Concept.inject(Hash.new(0)){|h,c| h[c.categories.count] += 1; h }
```

### Mean = 6.4

```ruby
histogram.inject(0){|s,(k,v)| s + k * v } / Concept.count.to_f
```

### Median = 5

```ruby
histogram.sort_by{|k,v| k }.inject(0){|s,(k,v)| break k if(s + v > Concept.count / 2); s + v}
```

### Samples

```ruby
Concept.inject([]){|s,c| break s if s.size == 5; s + (c.categories.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/#{c.name.gsub(" ","_")})"}
```

#### With 0 categories

 * [Government of Ghana](http://en.wikipedia.org/wiki/Government_of Ghana)
 * [Pyrenoid](http://en.wikipedia.org/wiki/Pyrenoid)
 * [Ileia](http://en.wikipedia.org/wiki/Ileia)
 * [Lakhnauti](http://en.wikipedia.org/wiki/Lakhnauti)
 * [Current United States Congress](http://en.wikipedia.org/wiki/Current_United States Congress)

#### With 1 categories

 * [Demographics of the Cayman Islands](http://en.wikipedia.org/wiki/Demographics_of the Cayman Islands)
 * [Continuum mechanics](http://en.wikipedia.org/wiki/Continuum_mechanics)
 * [Politics of the Comoros](http://en.wikipedia.org/wiki/Politics_of the Comoros)
 * [Creaky voice](http://en.wikipedia.org/wiki/Creaky_voice)
 * [Crystallographic defect](http://en.wikipedia.org/wiki/Crystallographic_defect)

#### With 2 categories

 * [Antiparticle](http://en.wikipedia.org/wiki/Antiparticle)
 * [Alligatoridae](http://en.wikipedia.org/wiki/Alligatoridae)
 * [AI-complete](http://en.wikipedia.org/wiki/AI-complete)
 * [The Bush (Alaska)](http://en.wikipedia.org/wiki/The_Bush (Alaska))
 * [Telecommunications in Belgium](http://en.wikipedia.org/wiki/Telecommunications_in Belgium)

**Remarks:** 
* There are articles without categories both in extraction results and Wikipedia  (e.g. Ileia) 
* There are some articles that lack category, although it is present in Wikipedia 
  (e.g. Government of Ghana). It seems they are wrongly processed, but also the assignment could
  have been provided after the dump was processed. Since the number of articles with 0 categories is
  very small (480), we won't bother with that issue so far
* There are some differences in the number of categories (e.g. Antiparticle), where the SQL based 
  assignments have more categories. This is due to the fact, that some categories are hidden in Wikipedia.

### Histogram

```ruby
histogram.sort{|(k1,v1),(k2,v2)| v1 == v2 ? k1 <=> k2 : v2 <=> v1 }.
  select{|k,v| v > 100 }.each{|k,v| puts "| #{k} | #{v} |"}
```

(limited to article count > 100)

| categories count | article count |
|------------------|---------------|
| 3 | 704254 |
| 4 | 565912 |
| 5 | 490740 |
| 6 | 418524 |
| 2 | 408932 |
| 7 | 350080 |
| 8 | 283077 |
| 9 | 219816 |
| 10 | 173039 |
| **1** | **138544** |
| 11 | 134500 |
| 12 | 102858 |
| 13 | 78879 |
| 14 | 61345 |
| 15 | 47540 |
| 16 | 37234 |
| 17 | 29462 |
| 18 | 22870 |
| 19 | 18312 |
| 20 | 14599 |
| 21 | 11755 |
| 22 | 9390 |
| 23 | 7732 |
| 24 | 6123 |
| 25 | 5000 |
| 26 | 4154 |
| 27 | 3322 |
| 28 | 2851 |
| 29 | 2347 |
| 30 | 1892 |
| 31 | 1644 |
| 32 | 1279 |
| 33 | 1102 |
| 34 | 920 |
| 35 | 728 |
| 36 | 667 |
| 37 | 559 |
| **0** | **480** |
| 38 | 464 |
| 39 | 385 |
| 40 | 352 |
| 41 | 324 |
| 42 | 300 |
| 43 | 201 |
| 44 | 201 |
| 45 | 193 |
| 46 | 162 |
| 47 | 138 |
| 48 | 125 |
| 49 | 111 |

**Remarks**:
* There is only a few articles with 0 categories (good result)
* The majority of articles has at leas 4 categories (very good result)