### Final results

|                           | count  |
|---------------------------|-------:|
| administrative categories | 126994 |
| **orphaned articles**     | 209093 | 
| including                 |        |
| disambiguation pages      | 187700 |
| lists                     | 17243  |
| redirects                 | 1077   |
| index pages               | 1543   |
| **other**                 | 1530   |

Remarks:
* here *orphaned articles* mean articles that doesn't have any non-administrative parent

Sample of **other** orphaned articles:

 * [Steeplejack](http://en.wikipedia.org/wiki/Steeplejack)
 * [Grammy Award for Best Performance by an Orchestra or Instrumentalist with Orchestra](http://en.wikipedia.org/wiki/Grammy_Award_for_Best_Performance_by_an_Orchestra_or_Instrumentalist_with_Orchestra)
 * [José Szapocznik](http://en.wikipedia.org/wiki/José_Szapocznik)
 * [Speeder](http://en.wikipedia.org/wiki/Speeder)
 * [Code page 437](http://en.wikipedia.org/wiki/Code_page_437)
 * [Closed monoidal category](http://en.wikipedia.org/wiki/Closed_monoidal_category)
 * [Text-based (computing)](http://en.wikipedia.org/wiki/Text-based_(computing))
 * [Cross-reference](http://en.wikipedia.org/wiki/Cross-reference)
 * [Civilian casualties and displacements during the Cyprus conflict](http://en.wikipedia.org/wiki/Civilian_casualties_and_displacements_during_the_Cyprus_conflict)
 * [Exocentric environment](http://en.wikipedia.org/wiki/Exocentric_environment)
 * [MacDonald sisters](http://en.wikipedia.org/wiki/MacDonald_sisters)
 * [User interface modeling](http://en.wikipedia.org/wiki/User_interface_modeling)
 * [Miscellaneous English Bible translations](http://en.wikipedia.org/wiki/Miscellaneous_English_Bible_translations)
 * [Rats, Bats and Vats series](http://en.wikipedia.org/wiki/Rats,_Bats_and_Vats_series)
 * [*-autonomous category](http://en.wikipedia.org/wiki/*-autonomous_category)
 * [Downsizing](http://en.wikipedia.org/wiki/Downsizing)
 * [Index of Korea-related articles (I)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(I))
 * [Index of Korea-related articles (S)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(S))
 * [Index of Korea-related articles (T)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(T))
 * [Index of Korea-related articles (V)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(V))
 * [Miniaturbibel](http://en.wikipedia.org/wiki/Miniaturbibel)
 * [Phraselator](http://en.wikipedia.org/wiki/Phraselator)
 * [Dagger compact category](http://en.wikipedia.org/wiki/Dagger_compact_category)
 * [List of languages by year of first Bible translation](http://en.wikipedia.org/wiki/List_of_languages_by_year_of_first_Bible_translation)
 * [Pliba](http://en.wikipedia.org/wiki/Pliba)
 * [Aircraft on ground](http://en.wikipedia.org/wiki/Aircraft_on_ground)
 * [The Kangaroo Kid](http://en.wikipedia.org/wiki/The_Kangaroo_Kid)
 * [CrossFit](http://en.wikipedia.org/wiki/CrossFit)
 * [Menu blinking](http://en.wikipedia.org/wiki/Menu_blinking)
 * [Triple-click](http://en.wikipedia.org/wiki/Triple-click)
 * [Intersection for the Arts Literary Series](http://en.wikipedia.org/wiki/Intersection_for_the_Arts_Literary_Series)
 * [Emergency manager](http://en.wikipedia.org/wiki/Emergency_manager)
 * [Webster's Home Reference Library](http://en.wikipedia.org/wiki/Webster's_Home_Reference_Library)
 * [East Midlands derby](http://en.wikipedia.org/wiki/East_Midlands_derby)
 * [Annual Review of Clinical Psychology](http://en.wikipedia.org/wiki/Annual_Review_of_Clinical_Psychology)
 * [Technische Hogeschool](http://en.wikipedia.org/wiki/Technische_Hogeschool)
 * [Scholar's Aid](http://en.wikipedia.org/wiki/Scholar's_Aid)
 * [Lehman's laws of software evolution](http://en.wikipedia.org/wiki/Lehman's_laws_of_software_evolution)
 * [Fair fighting](http://en.wikipedia.org/wiki/Fair_fighting)
 * [Eurochicago.com](http://en.wikipedia.org/wiki/Eurochicago.com)
 * [Cater MetroTrolley](http://en.wikipedia.org/wiki/Cater_MetroTrolley)
 * [List of Deep Fields](http://en.wikipedia.org/wiki/List_of_Deep_Fields)
 
### Blacklisted names

```ruby
universal_match = %w{wiki}
prefix_match = %w{template user portal navigation maintenance translation disambig ambig article 
  redirect infobox dispute sockpuppet image link reference scope proofreader collaboration}
strict_match = %w{list lists category categories page pages review reviews}
blacklist = /#{universal_match * "|"}|(\b(#{prefix_match * "|"}))|(\b(#{strict_match * "|"})\b)/i
categories = Category.select{|c| c.name =~ blacklist }
categories.inject(0){|s,c| s + c.concepts.inject(0){|s,a| s + (a.categories.count == 1 ? 1 : 0 ) } }
```

| Name fragment | Count | Orphaned articles| Remarks |
|---------------|------:|-----------------:|---------|
| wiki          | 34093 | 57 | Universal match |
| lists         | 8662  | 7315 | Probably list pages |
| template      | 13612 | 2 | |
| user          | 4308  | 31 | |
| portal        | 2041  | 10 | |
| categories    | 1125  | 22 | |
| articles      | 65583 | 169 | |
| pages         | 853 | 144 | |
| sockpuppets   | 13262 |  0 | |
| redirects     | 1766 | 54 | |
| reviews       | 101 | 1 | |
| navigation    | 4637 | 29 | |
| list          | 2618 | 55 | strict match |
| images        | 2267 | 32 | |
| maintenance   | 84 | 24 | |
| translation   | 605 | 32 | |
| disambig      | 1612 | 20 | |
| links         | 568 | 7 | |
| references    | 379 | 8 | |
| infobox       | 1369 | 7 | |
| **combined**  | **129382** | 8026 | some black-listed words give overlapping category sets|

Remarks:
* here *orphaned articles* mean articles that have only 1 parent, which is blacklisted

### Wikipedia administration

Main category: [Wikipedia administration](http://en.wikipedia.org/wiki/Category:Wikipedia_administration)

```ruby
admin = Category.find_by_name("Wikipedia administration")
children = []
children[0] = admin.children.to_a
children[1] = children[0].inject([]){|s,c| s + c.children.to_a }
children[2] = children[1].inject([]){|s,c| s + c.children.to_a }
# include stub in blacklist!
3.times do |index| 
  puts "--- #{index} ---"
  not_rejected = children[index].reject{|c| c.name =~ blacklist}
  puts not_rejected.size
  not_rejected.sample(30).each do |category| 
    puts "#{category.name}"
    category.parents.each do |parent| 
      next if(admin == parent || children[0].include?(parent) || children[1].include?(parent))
      next if(parent.name =~ blacklist)
      puts " - #{parent.name}"
    end
  end
end
```

| relationship | count | not blacklisted | remarks |
|--------------|------:|----------------:|---------|
| children | 85 | 3 |no false-positivies, almost all have wikipedia in name |
| grand children | 1305 | 126 | no false-positives |
| grand-grand children | 37576 | 9131 | there are false positives (sample below) |

Grand-grand children false positives (in 100 sample):
* Manchester College
* 21st-century Welsh writers
* Fictional pimps
* Albums by Pakistani artists by genre
* People from Leigh
* Italian pool players
* Waikato

**Remarks**:
* out of 37 thousand grand-grand children 9.5 thousand are **not** filtered-out by the blacklist 
  (extended with the **stub** keyword), most of the remaining categories seem to be valid, e.g.
  * Ruins albums
  * 1940s American animated films
  * Lincoln
  * Spouses of politicians
  * Works originally published in periodicals
  * Populated places in Arkansas by county
  * Anime television series by date
  * Musicians from Sheffield
  * Olympic competitors for Poland
  * Limburg
  * Soul-jazz drummers
  * Constructed scripts
  * People from Castlemaine, Victoria
  * Kilkenny hurlers by club
  * People of the Caucasian War
  * Seychellois democracy activists
  * 17th-century Chinese people
  * Musicians by city
  * Gatsibo District


### Wikipedia categories

```ruby
wikipedia = Category.find_by_name("Wikipedia categories")
wikipedia.children.each do |child|
  puts "| #{child.name} | #{child.children.count} | " + 
    "#{child.children.reject{|c| c.name =~ blacklist}.size} | |"
end
```

| category | children | not blacklisted children | remarks |
|----------|---------:|------------------------:|---------|
| Wikipedia categorization | 14 | 0 | should be blacklisted |
| Hidden categories | 11958 | 1438 | should be blacklisted |
| Disambiguation categories | 1027 | 1017 | should be blacklisted |
| All redirect categories | 276 | 3 | doesn't contain anything |
| Container categories | 4657 | 3752 | regular categories, should not be blacklisted |
| Set categories | 39 | 37 | only regular categories, should not be blacklisted |
| Categories by parameter | 14 | 0 | should be blacklisted |
| Ultra-dense servers | 0 | 0 | invalid assignment, corrected after 1st October |
| Tracking categories | 583 | 165 | should be blacklisted |

### Wikipedia category template

| template |  count | not blacklisted |
|----------|--------|-----------------|
| Wikipedia category | 10636 | 901 |


### Parents of categories with 0 articles and 0 children

| Category | Number of child categories (0 art., 0 ch.) |
|----|----|
| [Wikipedia soft redirected categories](http://en.wikiepdia.org/wiki/Category:Wikipedia soft redirected categories) | 21293 |
| [Wikipedia template categories](http://en.wikiepdia.org/wiki/Category:Wikipedia template categories) | 18042 |
| [Noindexed pages](http://en.wikiepdia.org/wiki/Category:Noindexed pages) | 10760 |
| [Suspected Wikipedia sockpuppets](http://en.wikiepdia.org/wiki/Category:Suspected Wikipedia sockpuppets) | 5999 |
| [Wikipedia sockpuppets](http://en.wikiepdia.org/wiki/Category:Wikipedia sockpuppets) | 3663 |
| [Hidden categories](http://en.wikiepdia.org/wiki/Category:Hidden categories) | 2289 |
| [Unassessed-Class articles](http://en.wikiepdia.org/wiki/Category:Unassessed-Class articles) | 1840 |
| [GA-Class articles](http://en.wikiepdia.org/wiki/Category:GA-Class articles) | 1813 |
| [B-Class articles](http://en.wikiepdia.org/wiki/Category:B-Class articles) | 1808 |
| [FA-Class articles](http://en.wikiepdia.org/wiki/Category:FA-Class articles) | 1805 |
| [C-Class articles](http://en.wikiepdia.org/wiki/Category:C-Class articles) | 1804 |
| [Start-Class articles](http://en.wikiepdia.org/wiki/Category:Start-Class articles) | 1803 |
| [Stub-Class articles](http://en.wikiepdia.org/wiki/Category:Stub-Class articles) | 1781 |
| [A-Class articles](http://en.wikiepdia.org/wiki/Category:A-Class articles) | 1778 |
| [NA-Class articles](http://en.wikiepdia.org/wiki/Category:NA-Class articles) | 1772 |
| [FL-Class articles](http://en.wikiepdia.org/wiki/Category:FL-Class articles) | 1771 |
| [List-Class articles](http://en.wikiepdia.org/wiki/Category:List-Class articles) | 1763 |
| [High-importance articles](http://en.wikiepdia.org/wiki/Category:High-importance articles) | 1624 |
| [NA-importance articles](http://en.wikiepdia.org/wiki/Category:NA-importance articles) | 1620 |
| [Mid-importance articles](http://en.wikiepdia.org/wiki/Category:Mid-importance articles) | 1615 |
| [Low-importance articles](http://en.wikiepdia.org/wiki/Category:Low-importance articles) | 1606 |
| [Top-importance articles](http://en.wikiepdia.org/wiki/Category:Top-importance articles) | 1598 |
| [Unknown-importance articles](http://en.wikiepdia.org/wiki/Category:Unknown-importance articles) | 1574 |
| [Template-Class articles](http://en.wikiepdia.org/wiki/Category:Template-Class articles) | 1437 |
| [Category-Class articles](http://en.wikiepdia.org/wiki/Category:Category-Class articles) | 1435 |
| [Commons category with local link same as on Wikidata](http://en.wikiepdia.org/wiki/Category:Commons category with local link same as on Wikidata) | 1360 |
| [Wikipedians by WikiProject](http://en.wikiepdia.org/wiki/Category:Wikipedians by WikiProject) | 1308 |
| [Disambig-Class articles](http://en.wikiepdia.org/wiki/Category:Disambig-Class articles) | 1294 |
| [File-Class articles](http://en.wikiepdia.org/wiki/Category:File-Class articles) | 1289 |
| [Project-Class articles](http://en.wikiepdia.org/wiki/Category:Project-Class articles) | 1248 |
| [Portal-Class articles](http://en.wikiepdia.org/wiki/Category:Portal-Class articles) | 1172 |
| [Disambiguation categories](http://en.wikiepdia.org/wiki/Category:Disambiguation categories) | 972 |
| [Redirect-Class articles](http://en.wikiepdia.org/wiki/Category:Redirect-Class articles) | 829 |
| [Book-Class articles](http://en.wikiepdia.org/wiki/Category:Book-Class articles) | 702 |
| [Wikipedia 1.0 assessments](http://en.wikiepdia.org/wiki/Category:Wikipedia 1.0 assessments) | 647 |
| [Commons category without a link on Wikidata](http://en.wikiepdia.org/wiki/Category:Commons category without a link on Wikidata) | 539 |
| [WikiProject templates](http://en.wikiepdia.org/wiki/Category:WikiProject templates) | 500 |
| [Monthly clean up category counter](http://en.wikiepdia.org/wiki/Category:Monthly clean up category counter) | 467 |
| [User templates by location](http://en.wikiepdia.org/wiki/Category:User templates by location) | 401 |
| [Album covers by recording artist](http://en.wikiepdia.org/wiki/Category:Album covers by recording artist) | 355 |
| [Comics images by artist](http://en.wikiepdia.org/wiki/Category:Comics images by artist) | 351 |
