### Final results

These are final results of administrative category identification. The methods used to identify them
are described in [[Finding administrative categories]].

|                           | count  |
|---------------------------|-------:|
| administrative categories | 128245 |
| stub categories           | 14668  |
| **orphaned articles**     | 208717 | 
| including                 |        |
| disambiguation pages      | 187697 |
| lists                     | 17230  |
| redirects                 | 1077   |
| index pages (index of, set index) | 1596   |
| data pages                | 130    |
| **other**                 | 987    |

Remarks:
* Here *orphaned articles* mean articles that don't have any non-administrative parent
* In most cases the following examlpes are poorly developed articles, 
  which were recently fixed/categorised (check out the article modification date - if it was modified
  after 1st of October 2013 it means that new categories could have been provided for it. You can also
  consult the exact history of the article.)

Sample of **other** orphaned articles:

 * [Grammy Award for Best Performance by a Vocal Group or Chorus](http://en.wikipedia.org/wiki/Grammy_Award_for_Best_Performance_by_a_Vocal_Group_or_Chorus)     
 * [Grammy Award for Best Male Rap Solo Performance](http://en.wikipedia.org/wiki/Grammy_Award_for_Best_Male_Rap_Solo_Performance)
 * [Five Races Under One Union](http://en.wikipedia.org/wiki/Five_Races_Under_One_Union)
 * [Code page 862](http://en.wikipedia.org/wiki/Code_page_862)
 * [Todd Clark](http://en.wikipedia.org/wiki/Todd_Clark)
 * [EBCDIC 1047](http://en.wikipedia.org/wiki/EBCDIC_1047)
 * [Yellow Pages Singapore](http://en.wikipedia.org/wiki/Yellow_Pages_Singapore)
 * [Post-traumatic embitterment disorder](http://en.wikipedia.org/wiki/Post-traumatic_embitterment_disorder)
 * [Forrester Creations](http://en.wikipedia.org/wiki/Forrester_Creations)
 * [Jippii](http://en.wikipedia.org/wiki/Jippii)
 * [China Railways CRH6](http://en.wikipedia.org/wiki/China_Railways_CRH6)
 * [Arlington P. Van Dyke](http://en.wikipedia.org/wiki/Arlington_P._Van_Dyke)
 * [Article 18 of the European Convention on Human Rights](http://en.wikipedia.org/wiki/Article_18_of_the_European_Convention_on_Human_Rights)
 * [Edinburgh College Students' Association](http://en.wikipedia.org/wiki/Edinburgh_College_Students'_Association)
 * [Ajnuj](http://en.wikipedia.org/wiki/Ajnuj)
 * [Normalized Compression Distance](http://en.wikipedia.org/wiki/Normalized_Compression_Distance)
 * [American Corporate Partners](http://en.wikipedia.org/wiki/American_Corporate_Partners)
 * [Mangrove Capital Partners](http://en.wikipedia.org/wiki/Mangrove_Capital_Partners)
 * [AtomPark](http://en.wikipedia.org/wiki/AtomPark)
 * [Generalized Epidemic Mean-Field Model](http://en.wikipedia.org/wiki/Generalized_Epidemic_Mean-Field_Model)
 * [Taxware](http://en.wikipedia.org/wiki/Taxware)
 * [Killing of Felani](http://en.wikipedia.org/wiki/Killing_of_Felani)
 * [Nassau Royale](http://en.wikipedia.org/wiki/Nassau_Royale)
 * [Tatva Kundalini](http://en.wikipedia.org/wiki/Tatva_Kundalini)
 * [Rumbai](http://en.wikipedia.org/wiki/Rumbai)
 * [Wendy Gaynor](http://en.wikipedia.org/wiki/Wendy_Gaynor)
 * [List of Dragon Drive characters](http://en.wikipedia.org/wiki/List_of_Dragon_Drive_characters)
 * [Biathlon at the 1988 Winter Olympics – Relay](http://en.wikipedia.org/wiki/Biathlon_at_the_1988_Winter_Olympics_–_Relay)
 * [Ken Frieden](http://en.wikipedia.org/wiki/Ken_Frieden)
 * [Jitu Shivhare](http://en.wikipedia.org/wiki/Jitu_Shivhare)
 * [HighestIncome](http://en.wikipedia.org/wiki/HighestIncome)
 * [Taste of the Kingsway](http://en.wikipedia.org/wiki/Taste_of_the_Kingsway)
 * [Michi Takahashi](http://en.wikipedia.org/wiki/Michi_Takahashi)
 * [Vienna Film Commission](http://en.wikipedia.org/wiki/Vienna_Film_Commission)
 * [Brij Behari Lal Butail](http://en.wikipedia.org/wiki/Brij_Behari_Lal_Butail)
 * [Charles L. Glaser](http://en.wikipedia.org/wiki/Charles_L._Glaser)
 * [Mario telò](http://en.wikipedia.org/wiki/Mario_telò)
 * [Alexandra Madar](http://en.wikipedia.org/wiki/Alexandra_Madar)
 
### Blacklisted names

This section contains data used during the research state, which means that there are names that
were not blacklisted. The actual list of blacklisted names is in the [project repository](/structureddynamics/wikipedia-umbel/tree/master/rlp/data/categories): `prefix_match`, `strict_match`, `universal_match`.

```ruby
universal_match = File.readlines("data/categories/universal_match.txt").map(&:chomp)
prefix_match = File.readlines("data/categories/prefix_match.txt").map(&:chomp)
strict_match = File.readlines("data/categories/strict_match.txt").map(&:chomp)
blacklist = /#{universal_match * "|"}|(\b(#{prefix_match * "|"}))|(\b(#{strict_match * "|"})\b)/i
categories = Category.select{|c| c.name =~ blacklist }
categories.inject(0){|s,c| s + c.concepts.inject(0){|s,a| s + (a.categories.count == 1 ? 1 : 0 ) } }
```

| Name fragment | Count | Orphaned articles| Remarks |
|---------------|------:|-----------------:|---------|
| wiki          | 34093 | 57 | Universal match |
| lists         | 8662  | 7315 | Probably list pages |
| template      | 13612 | 2 | |
| user          | 4308  | 31 | popular category: user interface is white-listed (via negative lookahead)|
| portal        | 2041  | 10 | |
| categories    | 1125  | 22 | |
| articles      | 65583 | 169 | |
| pages         | 853 | 144 | |
| sockpuppets   | 13262 |  0 | |
| redirects     | 1766 | 54 | |
| reviews       | 101 | 1 | not blacklisted |
| navigation    | 4637 | 29 | not blacklisted, many topic categories|
| list          | 2618 | 55 | strict match |
| images        | 2267 | 32 | |
| maintenance   | 84 | 24 | not blacklisted, few categories |
| translation   | 605 | 32 | not blacklisted, few categories |
| disambig      | 1612 | 20 | |
| links         | 568 | 7 | not blacklisted, few categories |
| references    | 379 | 8 | not blacklisted, few categories |
| infobox       | 1369 | 7 | |
| -Class        | 38101 | | filtered out by *articles* black-word |
| -importance   | 15344 | |  filtered out by *articles* black-word |
| navigational boxes | 4536 | 0 | |
| defunct | 2709 | 1186 | not blacklisted, they convey meaning, many orphaned articles |
| **combined**  | **129382** | 8026 | some black-listed words give overlapping category sets|

Remarks:
* here *orphaned articles* mean articles that have only 1 parent, which is blacklisted

### Wikipedia administration

`Wikipedia administration` category contains administrative categories. During the research
the maximal depth of the category tree rooted in this category was determined to 2. Grand-grand children
contained many false-positives. This stats include the detailed numbers.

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
    puts " * #{category.name}"
=begin
    category.parents.each do |parent| 
      next if(admin == parent || children[0].include?(parent) || children[1].include?(parent))
      next if(parent.name =~ blacklist)
      puts "   * #{parent.name}"
    end
=end
  end
end
```

| relationship | count | not blacklisted | remarks |
|--------------|------:|----------------:|---------|
| children | 85 | 5 |no false-positivies, almost all have wikipedia in name |
| grand children | 1305 | 203 | no false-positives |
| grand-grand children | 37576 | 9350 | there are false positives (sample below) |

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
 * Pumping stations
 * Sportspeople from Split, Croatia
 * Awards by type of recipient
 * Topps Comics characters
 * Musicians from Dublin
 * People by city in Wisconsin
 * GAR/36
 * Belizean women by occupation
 * Musicians from Cairo
 * Criminals from Nebraska
 * Culture by continent
 * Leadership training
 * Special-purpose aircraft 1990–1999
 * Fictional pedophiles
 * Thunder Bay Thunder Cats players
 * *Use Jamaican English*
 * AOL shared proxies
 * Croatian female athletes
 * Populated places in Zakarpattia Oblast
 * Bangladeshi democracy activists
 * LGBT-related media in Spain
 * 12th-century novelists
 * Robots by year
 * *Monthly clean up category counter*
 * Bilateral trading relationships
 * Government of Texas
 * Companies based in New Mexico by city
 * Yoshinogawa, Tokushima
 * Country music albums
 * Albums by Algerian artists by genre


### Wikipedia categories

Similar approach as with `Wikipedia administration` category. But we have to white-list some children
of the category, since they were regular categories.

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

All categories with that template were blacklisted.

| template |  count | not blacklisted by other methods |
|----------|--------|-----------------|
| Wikipedia category | 10636 | 901 |


### Parents of categories with 0 articles and 0 children

These categories are parents of categories that don't contain any articles and child categories.
This list was used in the preliminary stage of the research and there is no method that would be 
based on the data.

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

**Remarks**: 
* most of these categories are filtered out by blacklisted words (templates/articles/categories)

