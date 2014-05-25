# temp

# Prepare data

1. ttl.rb reads `short_abstracts_en.ttl` and outputs two files:
  * `resources` - titles of pages
  * `abstracts` - abstracts of corresponding pages

2. Find first sentences of abstracts: `java -cp stanford-parser.jar:. Sentences abstracts > abstracts_first`

3. Join corresponding lines in files: `ruby join_lines.rb resources abstracts resources_abstracts.csv`

4. Join corresponding lines in files: `ruby join_lines.rb csv resources_abstracts.csv normal abstracts_first resources_abstracts_first.csv`

# Filter

1. Find entries with defined words in first sentences: `ruby filter1.rb`
  * `ok1.csv` - (3,742,515)
  * `next1.csv` - abstracts needed further analysis (261,963)

2. Remove brackets:
  * `ok2.csv` - (14,941)
  * `next2.csv` - (247,022)
    * 18514 "List"
    * 8511 "season"
    * 8136 "team"
    * 5495 "Olympics"
    * 4196 "Championship"
    * 1988 "discography"
    * 1894 "railway station"

> Despite of category names parsing we should also find heads in all article titles.

> `gem install stanford-core-nlp`

3. Fixing sentence segmentation by joining short sentences.

There is about 7000 sentences with only one word.
Minimal number of words in sentence is 2 (without counting words in name of entitle).

There was an idea: join sentences until you have some verb. However Stanford POS tagger makes a lot of errors. Maybe using list of all verbs will be better.

  * `ok3.csv` - (12,201)
  * `next3.csv` - (213,339)
    * 9,454 - `TITLE+' (is|are|was|were|refer|refers|describe|describes)`
    * 16,614 - `TITLE+' ?,`
    * 74,285 - `(is|are|was|were|refer|refers|describe|describes)` in second sentence
  * `bad3.csv` - abstracts shorter than 2 words (21482)

> memory leak?

# DBpedia parsing errors

* http://en.wikipedia.org/wiki/Touch_typing

# Nominal words connected with prepositions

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

# Errors

These are identified types, that are incorrect and should be fixed or rejected.

| Word | Example |
| --- | --- |
| common for/in | Passive voice is a grammatical voice common in many of the world's languages. |
| counterpart to/of | Supergirl is a female counterpart to Superman. |

> Should be without adjectives?