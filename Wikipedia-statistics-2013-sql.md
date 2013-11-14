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
3.times do |index|
  Concept.inject([]) do |selected,concept| 
    break selected if selected.size == 5
    selected + (concept.categories.count == index && rand < 0.1 ? [concept] : [])
  end.each do |concept| 
    puts " * [#{concept.name}](http://en.wikipedia.org/wiki/#{concept.name.gsub(" ","_")})"
    concept.categories.each do |cat|
      puts "   * [#{cat.name}](http://en.wikipedia.org/wiki/Category:#{cat.name.gsub(" ","_")})"
    end
  end
end
```

#### With 0 categories

 * [Four Cardinal Principles](http://en.wikipedia.org/wiki/Four_Cardinal_Principles)
 * [Biathlon at the 1960 Winter Olympics](http://en.wikipedia.org/wiki/Biathlon_at_the_1960_Winter_Olympics)
 * [The Casinos](http://en.wikipedia.org/wiki/The_Casinos)
 * [Mary Alexander](http://en.wikipedia.org/wiki/Mary_Alexander)
 * [Good Time Boys](http://en.wikipedia.org/wiki/Good_Time_Boys)
 * [Government of Ghana](http://en.wikipedia.org/wiki/Government_of_Ghana)
 * [Pyrenoid](http://en.wikipedia.org/wiki/Pyrenoid)
 * [Ileia](http://en.wikipedia.org/wiki/Ileia)
 * [Lakhnauti](http://en.wikipedia.org/wiki/Lakhnauti)

#### With 1 category

 * [Antianginal](http://en.wikipedia.org/wiki/Antianginal)
   * [Antianginals](http://en.wikipedia.org/wiki/Category:Antianginals)
 * [Book of Haggai](http://en.wikipedia.org/wiki/Book_of_Haggai)
   * [Minor Prophets](http://en.wikipedia.org/wiki/Category:Minor_Prophets)
 * [Continuum mechanics](http://en.wikipedia.org/wiki/Continuum_mechanics)
   * [Continuum mechanics](http://en.wikipedia.org/wiki/Category:Continuum_mechanics)
 * [Politics of the Comoros](http://en.wikipedia.org/wiki/Politics_of_the_Comoros)
   * [Politics of Comoros](http://en.wikipedia.org/wiki/Category:Politics_of_Comoros)
 * [Compactron](http://en.wikipedia.org/wiki/Compactron)
   * [Vacuum tubes](http://en.wikipedia.org/wiki/Category:Vacuum_tubes)

#### With 2 categories

 * [Abzyme](http://en.wikipedia.org/wiki/Abzyme)
   * [Enzyme stubs](http://en.wikipedia.org/wiki/Category:Enzyme_stubs)
   * [Monoclonal antibodies](http://en.wikipedia.org/wiki/Category:Monoclonal_antibodies)
 * [Antiderivative](http://en.wikipedia.org/wiki/Antiderivative)
   * [Integral calculus](http://en.wikipedia.org/wiki/Category:Integral_calculus)
   * [Linear operators in calculus](http://en.wikipedia.org/wiki/Category:Linear_operators_in_calculus)
 * [Armed Forces of Bosnia and Herzegovina](http://en.wikipedia.org/wiki/Armed_Forces_of_Bosnia_and_Herzegovina)
   * [Articles with missing files](http://en.wikipedia.org/wiki/Category:Articles_with_missing_files)
   * [Military of Bosnia and Herzegovina](http://en.wikipedia.org/wiki/Category:Military_of_Bosnia_and_Herzegovina)
 * [Transport in Botswana](http://en.wikipedia.org/wiki/Transport_in_Botswana)
   * [CIA World Factbook cleanup](http://en.wikipedia.org/wiki/Category:CIA_World_Factbook_cleanup)
   * [Transport in Botswana](http://en.wikipedia.org/wiki/Category:Transport_in_Botswana)
 * [Book of Joel](http://en.wikipedia.org/wiki/Book_of_Joel)
   * [1st-millennium BC books](http://en.wikipedia.org/wiki/Category:1st-millennium_BC_books)
   * [Minor Prophets](http://en.wikipedia.org/wiki/Category:Minor_Prophets)
 

**Remarks:** 
* There are articles without categories both in extraction results and Wikipedia  (e.g. Ileia) 
* There are some articles that lack category, although it is present in Wikipedia 
  (e.g. The Casinos, Government of Ghana). It seems they are wrongly processed, 
  but also the assignment could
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

## Number of articles per category

```ruby
histogram = Category.inject(Hash.new(0)){|h,c| h[c.concepts.count] += 1; h }
```

### Mean = 26.3

### Median = 3

### Samples

```ruby
Category.inject([]){|s,c| break s if s.size == 5; s + (c.concepts.count == 2 && rand < 0.1 ? [c] : []) }.
  each do |cat| 
    puts " * [#{cat.name}](http://en.wikipedia.org/wiki/Category:#{cat.name.gsub(" ","_")})"
    cat.concepts.each do |concept|
      puts "   * [#{concept.name}](http://en.wikipedia.org/wiki/#{concept.name.gsub(" ","_")})"
    end
  end
```

#### With 0 articles

 * [Smashing Pumpkins albums](http://en.wikipedia.org/wiki/Category:Smashing_Pumpkins_albums)
 * [Post-colonial theory](http://en.wikipedia.org/wiki/Category:Post-colonial_theory)
 * [Student societies](http://en.wikipedia.org/wiki/Category:Student_societies)
 * [Musicians by nationality](http://en.wikipedia.org/wiki/Category:Musicians_by_nationality)
 * [Ice hockey teams](http://en.wikipedia.org/wiki/Category:Ice_hockey_teams)

#### With 1 articles

 * [Latvian society](http://en.wikipedia.org/wiki/Category:Latvian_society)
   * [Culture of Lithuania](http://en.wikipedia.org/wiki/Culture_of_Lithuania)
 * [Islands](http://en.wikipedia.org/wiki/Category:Islands)
   * [Stockholm](http://en.wikipedia.org/wiki/Stockholm)
 * [Electronic documents](http://en.wikipedia.org/wiki/Category:Electronic_documents)
   * [Mos Teutonicus](http://en.wikipedia.org/wiki/Mos_Teutonicus)
 * [Chickasaw tribe](http://en.wikipedia.org/wiki/Category:Chickasaw_tribe)
   * [List of Canadian musicians](http://en.wikipedia.org/wiki/List_of_Canadian_musicians)
 * [Honduran politicians](http://en.wikipedia.org/wiki/Category:Honduran_politicians)
   * [List of sects in the Latter Day Saint movement](http://en.wikipedia.org/wiki/List_of_sects_in_the_Latter_Day_Saint_movement)
 

#### With 2 articles

 * [Canada](http://en.wikipedia.org/wiki/Category:Canada)
   * [Outline of Venezuela](http://en.wikipedia.org/wiki/Outline_of_Venezuela)
   * [Venezuela](http://en.wikipedia.org/wiki/Venezuela)
 * [Antigua and Barbuda](http://en.wikipedia.org/wiki/Category:Antigua_and_Barbuda)
   * [Outline of Cuba](http://en.wikipedia.org/wiki/Outline_of_Cuba)
   * [Cuba](http://en.wikipedia.org/wiki/Cuba)
 * [Saint Vincent and the Grenadines](http://en.wikipedia.org/wiki/Category:Saint_Vincent_and_the_Grenadines)
   * [Outline of Saint Lucia](http://en.wikipedia.org/wiki/Outline_of_Saint_Lucia)
   * [Saint Lucia](http://en.wikipedia.org/wiki/Saint_Lucia)
 * [World War I guns](http://en.wikipedia.org/wiki/Category:World_War_I_guns)
   * [Outline of Estonia](http://en.wikipedia.org/wiki/Outline_of_Estonia)
   * [Estonia](http://en.wikipedia.org/wiki/Estonia)
 * [Jazz composers](http://en.wikipedia.org/wiki/Category:Jazz_composers)
   * [Jazz](http://en.wikipedia.org/wiki/Jazz)
   * [Outline of jazz](http://en.wikipedia.org/wiki/Outline_of_jazz)
 

**Remarks:** 

### Histogram

(limited to number of categories > 1000)

| 0 | 264591 |
| 1 | 140310 |
| 2 | 93190 |
| 3 | 69408 |
| 4 | 54264 |
| 5 | 43434 |
| 6 | 35223 |
| 7 | 29578 |
| 8 | 25278 |
| 9 | 22281 |
| 10 | 19241 |
| 11 | 16892 |
| 12 | 14959 |
| 13 | 13129 |
| 14 | 11889 |
| 15 | 10575 |
| 16 | 9629 |
| 17 | 8759 |
| 18 | 7924 |
| 19 | 7318 |
| 20 | 6747 |
| 21 | 6292 |
| 22 | 5552 |
| 23 | 5464 |
| 24 | 5035 |
| 25 | 4552 |
| 26 | 4331 |
| 27 | 3954 |
| 28 | 3692 |
| 29 | 3555 |
| 30 | 3346 |
| 31 | 3112 |
| 32 | 3016 |
| 33 | 2735 |
| 34 | 2648 |
| 35 | 2598 |
| 37 | 2352 |
| 36 | 2340 |
| 38 | 2214 |
| 39 | 2103 |
| 40 | 2042 |
| 41 | 1899 |
| 42 | 1786 |
| 44 | 1753 |
| 43 | 1685 |
| 45 | 1584 |
| 46 | 1515 |
| 47 | 1475 |
| 48 | 1390 |
| 51 | 1336 |
| 49 | 1334 |
| 50 | 1330 |
| 52 | 1286 |
| 55 | 1169 |
| 53 | 1166 |
| 54 | 1137 |
| 56 | 1115 |
| 57 | 1075 |
| 59 | 1040 |
| 58 | 1034 |
