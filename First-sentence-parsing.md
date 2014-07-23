We want to find corresponding Umbel concepts for article by parsing the introductory
sentences of the articles.

## Resources

### Wikipedia dump

Wikipedia creates special dumps for Yahoo "Extracted page abstracts for Yahoo" - 
http://dumps.wikimedia.org/enwiki/latest/enwiki-latest-abstract.xml

They are using simple cleaning methods with regular expressions (http://www.mediawiki.org/wiki/Extension:ActiveAbstract). It causes a lot of errors, because wikitext have to be parsed.

#### Example of an error

Cyclophora glomerata - http://en.wikipedia.org/wiki/Cyclophora_glomerata
```
{{italic title}}
{{Taxobox       
| name = Cyclophora glomerata
| image = 
| image_size = 
| image_caption = 
| image2 = 
| regnum = [[Animal]]ia
| phylum = [[Arthropod]]a
| classis = [[Insect]]a
| ordo = [[Lepidoptera]]
| familia = [[Geometridae]]
| genus = ''[[Cyclophora (moth)|Cyclophora]]''
| species = '''''C. glomerata'''''
| binomial = ''Cyclophora glomerata''
| binomial_authority = (Warren, 1903)<ref>{{cite web|title=Home of Ichneumonoidea|publisher=Dicky Sick Ki Yu|accessdate=2013|work=Taxapad|date=1997-2012|url=http://www.taxapad.com/local.php?taxonidLC=82838466}}</ref>
| synonyms =
*''Perixera glomerata'' <small>Warren, 1903</small>
*''Anisodes glomerata''
*''Prostenodes comosa'' <small>Warren, 1903</small>
*''Anisodes glomerata collusa'' <small>Prout, 1938</small>
}}
'''''Cyclophora glomerata''''' is a [[moth]] in the [[Geometridae]] family. It is found in [[New Guinea]] and on [[Seram]], [[Borneo]] and [[Sulawesi]].<ref>[http://www.mothsofborneo.com/part-10/cosymbiini/cosymbiini_3_2.php The Moths of Borneo]</ref>

==Subspecies==
*''Cyclophora glomerata glomerata'' (New Guinea, Seram, Borneo)
*''Cyclophora glomerata collusa'' <small>(Prout, 1938)</small> (Sulawesi)

==References==
{{Reflist}}
{{commons}}
{{wikispecies}}

[[Category:Animals described in 1903]]
[[Category:Cyclophora]]

{{Sterrhinae-stub}}
```

Abstract in the Wikipedia dump:
```
| synonyms =
```

The Regular expression is causing the error, because there is a nested `}}` in the template:
```php
$text = preg_replace( '#\\{\\{.*?\\}\\}#s', '', $text ); // template calls
```

### DBpedia

[DBpedia abstracts generated from Wikipedia dump from late March 2013](http://downloads.dbpedia.org/3.9/en/short_abstracts_en.ttl.bz2)

There is about 20k missing abstracts out of 4M articles (0.5%), half of them are lists and date-related lists of events.

#### Examples

##### Empty abstracts

Wiktionary redirects:
* http://en.wikipedia.org/wiki/Ttul
* http://en.wikipedia.org/wiki/Account_suicide
* http://en.wikipedia.org/wiki/LYLAB

Potentially valuable Articles without abstracts:
* http://en.wikipedia.org/wiki/Forms_of_energy
* http://en.wikipedia.org/wiki/Coats_of_arms_of_Cyprus
* http://en.wikipedia.org/wiki/Generalized_Jacobian
* http://en.wikipedia.org/wiki/Solomonari
* http://en.wikipedia.org/wiki/Hungen
* http://en.wikipedia.org/wiki/A
* http://en.wikipedia.org/wiki/Anarchism

##### Errors

Parsed list pages:
* http://dbpedia.org/page/List_of_anthropologists
* http://dbpedia.org/resource/Index_of_economics_articles

Others:
* http://dbpedia.org/resource/Japanese_proverbs

## Parsing

### Data preparation

1. [extract_abstracts_from_dbpedia.rb](/structureddynamics/wikipedia-umbel/blob/master/first-sentence-parsing/utils/extract_abstracts_from_dbpedia.rb) reads `short_abstracts_en.ttl` and outputs two files:
  * `resources` - titles of pages
  * `abstracts` - abstracts of corresponding pages

2. Find first sentences of abstracts: `java -cp stanford-parser.jar:. Sentences abstracts > abstracts_first`

3. Join corresponding lines in files: `ruby join_lines.rb resources abstracts resources_abstracts.csv`

4. Join corresponding lines in files: `ruby join_lines.rb csv resources_abstracts.csv normal abstracts_first resources_abstracts_first.csv`

### Tokenization

We used Stanford Tokenizer (http://nlp.stanford.edu/downloads/tokenizer.shtml) to divide abstracts into sentences and focus only on first.

| Number of words | Number of sentences | 
|---|---|
| 0 | 19898 |
| 1 | 6066 |
| 2 | 3690 |
| 3 | 5614 |
| 4 | 6806 |
| 5 | 8463 |
| 6 | 28732 |
| 7 | 44935 |
| 8 | 54355 |

The most common words in first sentences:

| Word | Number of sentences | 
|---|---|
| is | 2806141 |
| was | 857207 |
| are | 99017 |
| were | 49205 |
| refer | 16064 |
| refers | 15973 |
| describe | 3151 |
| describes | 3866 |

Number of sentences not having words mentioned above: 261963 (6.5%).

Tokenizer make errors while determining sentence boundaries. By merging first two sentences in case of not having above words we can reduce this amount to 152279 (3.8%). Other approach may be joining sentences while not having verb in first one.

> Creating file with sentences in new lines for Stanford Parser remember about removing new lines form sentences and other special characters, i.e. U+2029.

### Used filters

Used preparation filters as regular expressions (with occurrences):
* `(+.*?\)+` - (multiple) parentheses (1314792)
* `\(.*` - unclosed parentheses (1319568)
* `(Listen)?\/.*?\/` - pronunciation (10105)
* `.*?\[edit\]` - error with HTML parsing (1011)
* ` ?\[+.*?\]+` - square brackets (5250)
* ` ?\{+.*?\}+` - curly brackets (3499)
* `.*?(\||\})\}` - curly brackets (4610)
* `\{{2,}.*` - multiple curly brackets (3356)
* `^[^ ]*?\]{2,} ?` - multiple square brackets (679)
* `Error: Image is invalid or non-existent\.` - error (150)

1331730 sentences were filtered.

### Ideas

* every sentence should end using dot
* after 'to be' may be some verb, e.g. 'was born'
* minimal number of words is 2 (excluding title words and 'the')
* every sentence should have verb
* other definition formats:
  * using comma (,) without verb, e.g. 'Apple, fruit'
  * using dash (-), e.g. 'Apple - fruit'
* remove brackets
* Stanford-parser can't parse too long sentences
* some of sentences starting form 'to be'

## Definition extraction

Having parsed tree of sentences and dependencies we extract definition phrases. The main rule indicating place of type is:
* dependencies `cop`, `nsubj` and `root` are connected with type

However there is a lot of examples, that indicate meaningless word, e.g. _name_, _genus_, _term_. These words were examined manually and used to develop more specific rules.

Also we used `conj_and` and `conj_or` dependencies to extract more than one definition.

### Example

Dependencies from Stanford Parser for sentence "Machaeridians are a group of armoured, segmented annelid worms, known from the Early Ordovician (Late Tremadoc) to Carboniferous.":

* **nsubj(_group-4_, Machaeridians-1)**
* **cop(_group-4_, are-2)**
* det(group-4, a-3)
* **root(ROOT-0, _group-4_)**
* amod(worms-10, armoured-6)
* amod(worms-10, segmented-8)
* amod(worms-10, annelid-9)
* **prep_of(group-4, _worms_-10)**
* vmod(group-4, known-12)
* det(Ordovician-16, the-14)
* nn(Ordovician-16, Early-15)
* prep_from(known-12, Ordovician-16)
* nn(Tremadoc-19, Late-18)
* appos(Ordovician-16, Tremadoc-19)
* prep_to(known-12, Carboniferous-22)

Bold relations indicate definition: _group_. However this word is on the list below and connects with preposition _of_. Algorithm follows `prep_of` relation and discovers real genus proximum: _worms_.

### Nominal words connected with prepositions

Nominal words, that connects with prepositions were manually examined.

| Word | Example |
| --- | --- |
| list of |  |
| name of | Macaria or Makaria is the name of two figures from ancient Greek religion and mythology. |
| name for | MI-6 is a colloquial name for the United Kingdom's Secret Intelligence Service. |
| type of | An anagram is a type of word play, the result of rearranging the letters of a word or phrase to produce a new word or phrase, using all the original letters exactly once; for example orchestra can be rearranged into carthorse. |
| group of | Machaeridians are a group of armoured, segmented annelid worms, known from the Early Ordovician (Late Tremadoc) to Carboniferous. |
| form of | Digital media is a form of electronic media where data are stored in digital (as opposed to analog) form. |
| genus of | Vaccinium is a genus of shrubs or dwarf shrubs in the plant Family Ericaceae. |
| genus in | Symphytum is a genus in the Boraginaceae family. |
| family of | The Indriidae (sometimes incorrectly spelled Indridae) are a family of strepsirrhine primates. |
| term for | A stadtholder, literally place holder, was a term for a "steward" or "lieutenant". |
| set of |  A trilogy is a set of three works of art that are connected, and that can be seen either as a single work or as three individual works. |
| branch of | Number theory (or arithmetic) is a branch of pure mathematics devoted primarily to the study of the integers. |
| **part of** | Poland is a part of the global tourism market with constantly increasing number of visitors. |
| **process of** | Foreskin restoration is the process of expanding the residual skin on the penis, through surgical or non-surgical methods, in an attempt to expand or restore the foreskin, which may have been removed by circumcision, with new tissue. |
| species of | Asclepias tuberosa is a species of milkweed native to eastern North America. |
| state of | In medicine, a coma (from the Greek κῶμα koma, meaning deep sleep) is a **state of** unconsciousness lasting more than six hours, in which a person: cannot be awakened; fails to respond normally to painful stimuli, light, or sound; lacks a normal sleep-wake cycle; and, does not initiate voluntary actions. The Free State of Thuringia is a federal **state of** Germany, located in the central part of the country. |
| collection of | Religion is a collection of cultural systems, belief systems, and worldviews that establishes symbols that relate humanity to spirituality and, sometimes, to moral values. |
| class of | Ethers are a class of organic compounds that contain an ether group — an oxygen atom connected to two alkyl or aryl groups — of general formula R–O–R'. |
| order of | Diprotodontia is a large order of about 120 marsupial mammals including the kangaroos, wallabies, possums, koala, wombats, and many others. |
| **act of** | Human sacrifice is the act of killing one or more human beings as part of a religious ritual (ritual killing). |
| breed of | The Shetland pony is a breed of pony originating in the Shetland Isles. |
| genre of | Comedy film is a genre of film in which the main emphasis is on humour. |
| piece of | A nose-jewel is a piece of jewellery that was worn on a woman's nose. |
| kind of | Chemisorption is a kind of adsorption which involves a chemical reaction between the surface and the adsorbate. |
| version of | Salsa criolla (or "Sarza criolla") is a South American version of salsa, composed of sliced onions accompanied by one or more of the following: cilantro, boiled or pickled beets, boiled potatoes, avocado, chili peppers and/or tomatoes. |
| variety of | Kamacite is a variety of iron. |
| word for | Shura is an Arabic word for "consultation". |
| **way of** | In electronics, noise temperature is one way of expressing the level of available noise power introduced by a component or source. |
| model of | The IBM 7040 was a historic but short-lived model of transistor computer built in the 1960s. |
| line of | The BlackBerry is a line of wireless handheld devices and services designed and marketed by Research In Motion Limited (RIM) operating as BlackBerry. |
| **brand of** | Chevrolet, also known as Chevy, is an American brand of vehicle produced by General Motors (GM). |
| subgenre of | The caper story is a subgenre of crime fiction. |
| plant in (genus, family) | Kudzu is a plant in the genus Pueraria in the pea family Fabaceae, subfamily Faboideae. |
| **link page for** | Abbeys and priories in Northern Ireland is a link page for any abbey, priory, friary or other religious house in Northern Ireland. |
| **variant of** | The Intel's i486SL is the power-saving **variant of** the i486DX microprocessor. ScriptBasic is a **scripting language variant of** BASIC. |
| sub-genre of | The Aga Saga is a sub-genre of the family saga of literature. |
| category of | Side-scan sonar (also sometimes called side scan sonar, sidescan sonar, side imaging sonar, side-imaging sonar and bottom classification sonar) is a category of sonar system that is used to effi   1080 ciently create an image of large areas of the sea floor. |
| **pair of** |  The Sir Leo Hielscher Bridges are a pair of road bridges on the Gateway Motorway (M1), which skirts the eastern suburbs of Brisbane, Queensland, Australia. |
| layer of | The tapetum lucidum is a layer of tissue in the eye of many vertebrate animals. |
| chain of | Condom World is a chain of stores in Puerto Rico that is dedicated to the sales of condoms, oils, Adult movies and other types of sex related products. |
| subset of | In ring theory, a branch of abstract algebra, an ideal is a special subset of a ring. |
| lists of | These are lists of cities in Switzerland. |
| groups of | Literary cycles are groups of stories grouped around common figures, often (though not necessarily) based on mythical figures or loosely on historic ones. |
| edition of | The 1983 ICC Cricket World Cup (also known as Prudential World Cup) was the third edition of the ICC Cricket World Cup tournament. |
| subgroup of | A sect is a subgroup of a religious, political or philosophical belief system, usually an offshoot of a larger religious group. |
| terms for | Scintillation or twinkling are generic terms for variations in apparent brightness or position of a distant luminous object viewed through a medium. |
| article about | This is an article about a men's penitentiary in Illinois in the United States. |
| example of | In mathematics, the Klein bottle is an example of a non-orientable surface; informally, it is a surface in which notions of left and right cannot be consistently defined. |
| **generalization of** | In mathematics, cardinal numbers, or cardinals for short, are a generalization of the natural numbers used to measure the cardinality (size) of sets. |
| suborder of |  The Amblycera are a large suborder of chewing lice, parasitic on both birds and mammals. |
| **predecessor to/of** | The Union of South Africa is the historic predecessor to the present-day Republic of South Africa. |
| **spelling of** | Shekinah, Shechinah, Shechina, or Schechinah, is the English spelling of a grammatically feminine Hebrew ancient blessing of God. |
| types of | Collective farming and communal farming are types of agricultural production in which the holdings of several farmers are run as a joint enterprise. |
| sets of | Primary colors are sets of colors that can be combined to make a useful range of colors. |
| clade of | Chameleons are a distinctive and highly specialized clade of lizards. |

### Errors

These are identified types, that are incorrect and should be fixed or rejected.

| Word | Example |
| --- | --- |
| common for/in | Passive voice is a grammatical voice common in many of the world's languages. |
| counterpart to/of | Supergirl is a female counterpart to Superman. |