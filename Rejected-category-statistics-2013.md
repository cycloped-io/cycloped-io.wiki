### Final results

|                           | count  |
|---------------------------|-------:|
| administrative categories | 132185 |
| **orphaned articles**     | 210825 | 
| including                 |        |
| disambiguation pages      | 187710 |
| lists                     | 17407  |
| redirects                 | 1077   |
| **other**                 | 4631   |

Remarks:
* here *orphaned articles* mean articles that doesn't have any non-administrative parent

Sample of **other** orphaned articles:

 * [Interwiki links](http://en.wikipedia.org/wiki/Interwiki_links)
 * [Preventive maintenance](http://en.wikipedia.org/wiki/Preventive_maintenance)
 * [Cut, copy, and paste](http://en.wikipedia.org/wiki/Cut,_copy,_and_paste)
 * [Bearing (navigation)](http://en.wikipedia.org/wiki/Bearing_(navigation))
 * [NAACP Image Award for Outstanding New Artist](http://en.wikipedia.org/wiki/NAACP_Image_Award_for_Outstanding_New_Artist)
 * [NAACP Image Award for Outstanding Duo or Group](http://en.wikipedia.org/wiki/NAACP_Image_Award_for_Outstanding_Duo_or_Group)
 * [Leading line](http://en.wikipedia.org/wiki/Leading_line)
 * [Text-based user interface](http://en.wikipedia.org/wiki/Text-based_user_interface)
 * [Ground speed](http://en.wikipedia.org/wiki/Ground_speed)
 * [Phenylenediamine](http://en.wikipedia.org/wiki/Phenylenediamine)
 * [Virtual desktop](http://en.wikipedia.org/wiki/Virtual_desktop)
 * [WindowShade](http://en.wikipedia.org/wiki/WindowShade)
 * [National Accreditation Authority for Translators and Interpreters](http://en.wikipedia.org/wiki/National_Accreditation_Authority_for_Translators_and_Interpreters)
 * [General theory of collaboration](http://en.wikipedia.org/wiki/General_theory_of_collaboration)
 * [Propionic acid (data page)](http://en.wikipedia.org/wiki/Propionic_acid_(data_page))
 * [Phosphorus trifluoride (data page)](http://en.wikipedia.org/wiki/Phosphorus_trifluoride_(data_page))
 * [*-autonomous category](http://en.wikipedia.org/wiki/*-autonomous_category)
 * [Electronic navigational chart](http://en.wikipedia.org/wiki/Electronic_navigational_chart)
 * [Menthol (data page)](http://en.wikipedia.org/wiki/Menthol_(data_page))
 * [Index of Korea-related articles (D)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(D))
 * [Index of Korea-related articles (Z)](http://en.wikipedia.org/wiki/Index_of_Korea-related_articles_(Z))
 * [Tom Scioli](http://en.wikipedia.org/wiki/Tom_Scioli)
 * [Cisco HDLC](http://en.wikipedia.org/wiki/Cisco_HDLC)
 * [Tetramine](http://en.wikipedia.org/wiki/Tetramine)
 * [Confraternity Bible](http://en.wikipedia.org/wiki/Confraternity_Bible)
 * [Telefunken Kompass Sender](http://en.wikipedia.org/wiki/Telefunken_Kompass_Sender)
 * [Tellos](http://en.wikipedia.org/wiki/Tellos)
 * [Shaman's Tears](http://en.wikipedia.org/wiki/Shaman's_Tears)
 * [Lithium tantalate (data page)](http://en.wikipedia.org/wiki/Lithium_tantalate_(data_page))
 * [Garōden](http://en.wikipedia.org/wiki/Garōden)
 * [C19H28O2](http://en.wikipedia.org/wiki/C19H28O2)
 * [Mark Lipsky](http://en.wikipedia.org/wiki/Mark_Lipsky)
 * [Ribbon knot](http://en.wikipedia.org/wiki/Ribbon_knot)
 * [Hydroxyamphetamine](http://en.wikipedia.org/wiki/Hydroxyamphetamine)
 * [Cyberpunx](http://en.wikipedia.org/wiki/Cyberpunx)
 * [Diphenylamine (data page)](http://en.wikipedia.org/wiki/Diphenylamine_(data_page))
 * [Sandy Paterson](http://en.wikipedia.org/wiki/Sandy_Paterson)
 * [Acetonitrile (data page)](http://en.wikipedia.org/wiki/Acetonitrile_(data_page))
 * [Polyad](http://en.wikipedia.org/wiki/Polyad)
 * [C2H5NO2](http://en.wikipedia.org/wiki/C2H5NO2)
 * [C4H6O5](http://en.wikipedia.org/wiki/C4H6O5)
 * [Larry Phillips (Washington politician)](http://en.wikipedia.org/wiki/Larry_Phillips_(Washington_politician))
 * [Coherence condition](http://en.wikipedia.org/wiki/Coherence_condition)
 * [Accessible category](http://en.wikipedia.org/wiki/Accessible_category)
 * [Disputed status of Olivenza](http://en.wikipedia.org/wiki/Disputed_status_of_Olivenza)
 * [Harley Brown](http://en.wikipedia.org/wiki/Harley_Brown)
 * [Methylpentane](http://en.wikipedia.org/wiki/Methylpentane)
 * [Golden Raspberry Award for Worst Supporting Actress](http://en.wikipedia.org/wiki/Golden_Raspberry_Award_for_Worst_Supporting_Actress)
 * [Code page 720](http://en.wikipedia.org/wiki/Code_page_720)
 * [Aluminium oxides](http://en.wikipedia.org/wiki/Aluminium_oxides)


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
| **combined**  | **129382** | 8026 | some black-listed words give overlapping category sets, computed for final black-list|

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
