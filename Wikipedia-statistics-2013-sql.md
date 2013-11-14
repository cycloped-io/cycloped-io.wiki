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
* There are some differences in the number of categories (e.g. Armed Forces of Bosnia and Herzegovina),
  where the SQL based assignments have more categories. This is due to the fact, that some 
  categories are hidden in Wikipedia.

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

### Median = 2

### Samples

```ruby
3.times do |index|
  Category.inject([]) do |selected,category| 
    break selected if selected.size == 5
    selected + (category.concepts.count == index && rand < 0.1 ? [category] : [])
  end.each do |cat| 
    puts " * [#{cat.name}](http://en.wikipedia.org/wiki/Category:#{cat.name.gsub(" ","_")})"
    cat.concepts.each do |concept|
      puts "   * [#{concept.name}](http://en.wikipedia.org/wiki/#{concept.name.gsub(" ","_")})"
    end
  end
end
```

#### With 0 articles

 * [Tohoku region](http://en.wikipedia.org/wiki/Category:Tohoku_region)
 * [Chugoku region](http://en.wikipedia.org/wiki/Category:Chugoku_region)
 * [Computability](http://en.wikipedia.org/wiki/Category:Computability)
 * [Lithuanian society](http://en.wikipedia.org/wiki/Category:Lithuanian_society)
 * [Ice hockey teams](http://en.wikipedia.org/wiki/Category:Ice_hockey_teams)

#### With 1 article

 * [Ancient philosophers](http://en.wikipedia.org/wiki/Category:Ancient_philosophers)
   * [Androcydes (Pythagorean)](http://en.wikipedia.org/wiki/Androcydes_(Pythagorean))
 * [New York City](http://en.wikipedia.org/wiki/Category:New_York_City)
   * [New York City](http://en.wikipedia.org/wiki/New_York_City)
 * [Directors](http://en.wikipedia.org/wiki/Category:Directors)
   * [Mazhar Kamran](http://en.wikipedia.org/wiki/Mazhar_Kamran)
 * [Northwest Territories](http://en.wikipedia.org/wiki/Category:Northwest_Territories)
   * [Northwest Territories](http://en.wikipedia.org/wiki/Northwest_Territories)
 * [Nunavut](http://en.wikipedia.org/wiki/Category:Nunavut)
   * [Nunavut](http://en.wikipedia.org/wiki/Nunavut)

#### With 2 articles

 * [Mathematics](http://en.wikipedia.org/wiki/Category:Mathematics)
   * [Mathematics](http://en.wikipedia.org/wiki/Mathematics)
   * [Institute of Mathematical Sciences (Spain)](http://en.wikipedia.org/wiki/Institute_of_Mathematical_Sciences_(Spain))
 * [Guyana](http://en.wikipedia.org/wiki/Category:Guyana)
   * [Outline of Guyana](http://en.wikipedia.org/wiki/Outline_of_Guyana)
   * [Guyana](http://en.wikipedia.org/wiki/Guyana)
 * [Nauru](http://en.wikipedia.org/wiki/Category:Nauru)
   * [Outline of Nauru](http://en.wikipedia.org/wiki/Outline_of_Nauru)
   * [Nauru](http://en.wikipedia.org/wiki/Nauru)
 * [Djibouti](http://en.wikipedia.org/wiki/Category:Djibouti)
   * [Outline of Djibouti](http://en.wikipedia.org/wiki/Outline_of_Djibouti)
   * [Djibouti](http://en.wikipedia.org/wiki/Djibouti)
 * [Chad](http://en.wikipedia.org/wiki/Category:Chad)
   * [Outline of Chad](http://en.wikipedia.org/wiki/Outline_of_Chad)
   * [Chad](http://en.wikipedia.org/wiki/Chad)

**Remarks:** 

* there are differences in popular categories (e.g. Mathematics), but they are due to recent changes
  in Wikipedia (new articles have updates from October and November - most probably category assignments)

### Histogram

(limited to number of categories > 10000)

| article count | category count | 
|---|---|
| 0 | 264590 |
| 1 | 140312 |
| 2 | 93189 |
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

**Remarks:**
* the categories with only a few articles are not a problem, since they contain many sub-categories

## Number of children

### Mean 2.712921312364017

### Median 0

### Samples

#### With 0 child/children

 * [The Afghan Whigs albums](http://en.wikipedia.org/wiki/Category:The_Afghan_Whigs_albums)
 * [Chubu region](http://en.wikipedia.org/wiki/Category:Chubu_region)
 * [ABBA members](http://en.wikipedia.org/wiki/Category:ABBA_members)
 * [Aminoglycoside antibiotics](http://en.wikipedia.org/wiki/Category:Aminoglycoside_antibiotics)
 * [FFT algorithms](http://en.wikipedia.org/wiki/Category:FFT_algorithms)

#### With 1 child/children

 * [Differential operators](http://en.wikipedia.org/wiki/Category:Differential_operators)
   * [Connection (mathematics)](http://en.wikipedia.org/wiki/Category:Connection_(mathematics))
 * [Orchestral percussion](http://en.wikipedia.org/wiki/Category:Orchestral_percussion)
   * [Cymbals](http://en.wikipedia.org/wiki/Category:Cymbals)
 * [Australian Labor Party politicians](http://en.wikipedia.org/wiki/Category:Australian_Labor_Party_politicians)
   * [Australian Labor Party politician stubs](http://en.wikipedia.org/wiki/Category:Australian_Labor_Party_politician_stubs)
 * [Chicago Blackhawks players](http://en.wikipedia.org/wiki/Category:Chicago_Blackhawks_players)
   * [Chicago Blackhawks captains](http://en.wikipedia.org/wiki/Category:Chicago_Blackhawks_captains)
 * [Irish philosophers](http://en.wikipedia.org/wiki/Category:Irish_philosophers)
   * [Irish logicians](http://en.wikipedia.org/wiki/Category:Irish_logicians)

#### With 2 child/children

 * [Multi-dimensional geometry](http://en.wikipedia.org/wiki/Category:Multi-dimensional_geometry)
   * [Polytopes](http://en.wikipedia.org/wiki/Category:Polytopes)
   * [Four-dimensional geometry](http://en.wikipedia.org/wiki/Category:Four-dimensional_geometry)
 * [Lexx](http://en.wikipedia.org/wiki/Category:Lexx)
   * [Lexx planets](http://en.wikipedia.org/wiki/Category:Lexx_planets)
   * [Lexx characters](http://en.wikipedia.org/wiki/Category:Lexx_characters)
 * [Star Trek fandom](http://en.wikipedia.org/wiki/Category:Star_Trek_fandom)
   * [Fan films based on Star Trek](http://en.wikipedia.org/wiki/Category:Fan_films_based_on_Star_Trek)
   * [Star Trek fan fiction](http://en.wikipedia.org/wiki/Category:Star_Trek_fan_fiction)
 * [Analytic philosophers](http://en.wikipedia.org/wiki/Category:Analytic_philosophers)
   * [Wittgensteinian philosophers](http://en.wikipedia.org/wiki/Category:Wittgensteinian_philosophers)
   * [Vienna Circle](http://en.wikipedia.org/wiki/Category:Vienna_Circle)
 * [Debating societies](http://en.wikipedia.org/wiki/Category:Debating_societies)
   * [Student debating societies in Ireland](http://en.wikipedia.org/wiki/Category:Student_debating_societies_in_Ireland)
   * [Student debating societies](http://en.wikipedia.org/wiki/Category:Student_debating_societies)

### Histogram

| Children number | Category number |
|---|---|
| 0 | 617136 |
| 1 | 159052 |
| 2 | 84861 |
| 3 | 46869 |
| 4 | 29764 |
| 5 | 21089 |
| 6 | 17510 |
| 7 | 11576 |
| 8 | 9212 |
| 10 | 8167 |
| 9 | 7572 |
| 11 | 5885 |
| 12 | 4626 |
| 13 | 3715 |
| 14 | 3149 |
| 15 | 2673 |
| 16 | 2347 |
| 17 | 2281 |
| 18 | 1895 |
| 19 | 1777 |
| 20 | 1662 |
| 21 | 1277 |
| 22 | 1062 |

## Number of parents

### Mean 2.71

### Median 3

### Samples 

#### With 0 parents

 * [Forms of Vishnu](http://en.wikipedia.org/wiki/Category:Forms_of_Vishnu)
 * [Television series by GRC Productions](http://en.wikipedia.org/wiki/Category:Television_series_by_GRC_Productions)
 * [Amṣar](http://en.wikipedia.org/wiki/Category:Amṣar)
 * [Characters created by Joe Quesada](http://en.wikipedia.org/wiki/Category:Characters_created_by_Joe_Quesada)
 * [2013 African Youth Championship squad templates](http://en.wikipedia.org/wiki/Category:2013_African_Youth_Championship_squad_templates)

#### With 1 parents

 * [Kanto region](http://en.wikipedia.org/wiki/Category:Kanto_region)
   * [Wikipedia soft redirected categories](http://en.wikipedia.org/wiki/Category:Wikipedia_soft_redirected_categories)
 * [Southwest Asian countries](http://en.wikipedia.org/wiki/Category:Southwest_Asian_countries)
   * [Wikipedia soft redirected categories](http://en.wikipedia.org/wiki/Category:Wikipedia_soft_redirected_categories)
 * [Real analysis](http://en.wikipedia.org/wiki/Category:Real_analysis)
   * [Mathematical analysis](http://en.wikipedia.org/wiki/Category:Mathematical_analysis)
 * [Alphabetic writing systems](http://en.wikipedia.org/wiki/Category:Alphabetic_writing_systems)
   * [Wikipedia soft redirected categories](http://en.wikipedia.org/wiki/Category:Wikipedia_soft_redirected_categories)
 * [Nonfiction books](http://en.wikipedia.org/wiki/Category:Nonfiction_books)
   * [Wikipedia soft redirected categories](http://en.wikipedia.org/wiki/Category:Wikipedia_soft_redirected_categories)

#### With 2 parents

 * [Star Control](http://en.wikipedia.org/wiki/Category:Star_Control)
   * [Adventure games set in space](http://en.wikipedia.org/wiki/Category:Adventure_games_set_in_space)
   * [Space opera video games](http://en.wikipedia.org/wiki/Category:Space_opera_video_games)
 * [Soundgarden](http://en.wikipedia.org/wiki/Category:Soundgarden)
   * [Commons category with local link same as on Wikidata](http://en.wikipedia.org/wiki/Category:Commons_category_with_local_link_same_as_on_Wikidata)
   * [Wikipedia categories named after musical groups](http://en.wikipedia.org/wiki/Category:Wikipedia_categories_named_after_musical_groups)
 * [Thrash metal albums](http://en.wikipedia.org/wiki/Category:Thrash_metal_albums)
   * [Heavy metal albums by genre](http://en.wikipedia.org/wiki/Category:Heavy_metal_albums_by_genre)
   * [Thrash metal](http://en.wikipedia.org/wiki/Category:Thrash_metal)
 * [Organic chemistry](http://en.wikipedia.org/wiki/Category:Organic_chemistry)
   * [Chemistry](http://en.wikipedia.org/wiki/Category:Chemistry)
   * [Commons category with local link same as on Wikidata](http://en.wikipedia.org/wiki/Category:Commons_category_with_local_link_same_as_on_Wikidata)
 * [Fawcett Comics characters](http://en.wikipedia.org/wiki/Category:Fawcett_Comics_characters)
   * [Comics characters by company](http://en.wikipedia.org/wiki/Category:Comics_characters_by_company)
   * [Fawcett Comics](http://en.wikipedia.org/wiki/Category:Fawcett_Comics)

### Histogram

| parents count | category count |
|---|---|
| 2 | 380057 |
| 3 | 296211 |
| 4 | 158135 |
| **1** | **145937** |
| 5 | 58647 |
| 6 | 14185 |
| 7 | 4562 |
| 8 | 1967 |
| 9 | 945 |
| 10 | 490 |
| **0** | **368** |
| 11 | 335 |
| 12 | 219 |
| 13 | 150 |

**Remarks:**
* only a few categories (368) don't have parents (good)
* most of the categories have at least 2 parents (good)

## Number of articles for categories with 0 children

### Mean 15.83

### Median 20

### Samples 

#### With 0 articles

 * [Smashing Pumpkins albums](http://en.wikipedia.org/wiki/Category:Smashing_Pumpkins_albums)
 * [Nonfiction books](http://en.wikipedia.org/wiki/Category:Nonfiction_books)
 * [Akkadian mythology](http://en.wikipedia.org/wiki/Category:Akkadian_mythology)
 * [Phrygian mythology](http://en.wikipedia.org/wiki/Category:Phrygian_mythology)
 * [San Francisco](http://en.wikipedia.org/wiki/Category:San_Francisco)

#### With 1 article

 * [Blind Faith albums](http://en.wikipedia.org/wiki/Category:Blind_Faith_albums)
   * [Blind Faith (Blind Faith album)](http://en.wikipedia.org/wiki/Blind_Faith_(Blind_Faith_album))
 * [Black Star albums](http://en.wikipedia.org/wiki/Category:Black_Star_albums)
   * [Mos Def & Talib Kweli Are Black Star](http://en.wikipedia.org/wiki/Mos_Def_&_Talib_Kweli_Are_Black_Star)
 * [Fat Truckers albums](http://en.wikipedia.org/wiki/Category:Fat_Truckers_albums)
   * [The First Fat Truckers Album Is for Sale](http://en.wikipedia.org/wiki/The_First_Fat_Truckers_Album_Is_for_Sale)
 * [1480s BC](http://en.wikipedia.org/wiki/Category:1480s_BC)
   * [1480s BC](http://en.wikipedia.org/wiki/1480s_BC)
 * [Atonal music](http://en.wikipedia.org/wiki/Category:Atonal_music)
   * [New Complexity](http://en.wikipedia.org/wiki/New_Complexity)

#### With 2 articles

 * [Lakota goddesses](http://en.wikipedia.org/wiki/Category:Lakota_goddesses)
   * [White Buffalo Calf Woman](http://en.wikipedia.org/wiki/White_Buffalo_Calf_Woman)
   * [Wohpe](http://en.wikipedia.org/wiki/Wohpe)
 * [EC 1.15.1](http://en.wikipedia.org/wiki/Category:EC_1.15.1)
   * [Superoxide reductase](http://en.wikipedia.org/wiki/Superoxide_reductase)
   * [Superoxide dismutase](http://en.wikipedia.org/wiki/Superoxide_dismutase)
 * [Middle-earth rivers](http://en.wikipedia.org/wiki/Category:Middle-earth_rivers)
   * [List of Middle-earth rivers](http://en.wikipedia.org/wiki/List_of_Middle-earth_rivers)
   * [Anduin](http://en.wikipedia.org/wiki/Anduin)
 * [Software Projects games](http://en.wikipedia.org/wiki/Category:Software_Projects_games)
   * [Jet Set Willy II](http://en.wikipedia.org/wiki/Jet_Set_Willy_II)
   * [Jet Set Willy](http://en.wikipedia.org/wiki/Jet_Set_Willy)
 * [84](http://en.wikipedia.org/wiki/Category:84)
   * [List of state leaders in 84](http://en.wikipedia.org/wiki/List_of_state_leaders_in_84)
   * [84](http://en.wikipedia.org/wiki/84)

### Histogram

| articles count | categories count |
|---|---|
| 0 | 125427 |
| 1 | 92373 |
| 2 | 60800 |
| 3 | 45685 |
| 4 | 35515 |
| 5 | 28210 |
| 6 | 22476 |
| 7 | 18771 |
| 8 | 15723 |
| 9 | 13750 |
| 10 | 11796 |
| 11 | 10329 |
