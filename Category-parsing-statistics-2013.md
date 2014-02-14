## Simple statistics on category names

* number of categories: 1 845 823
* number of categories with 0 pages and 0 subcategories: 769 453
* number of categories with >0 pages or >0 subcategories: 1 076 297
 * LIKE % stubs : 12 001
 * LIKE % articles : 37 832
 * LIKE % by % : 67 246
 * LIKE % in % : 33 9905
 * LIKE % of % : 170 827
 * REGEXP ^[0-9]{4}[^0-9] : 166 795

### Parsed with Stanford Parser

| Category names having | Count |
| --- | --- |
| preposition phrase | 617085 |
| "," | 74565 |
| ":" | 1845 |
| "--" | 17595 |
| brackets | 22767 |
| recognized word as VBZ (e.g. matches, shows) | 3624 |
| all | 1076297 |

## Syntactic trees

We performed statistics about all syntactic trees of category names. Top 10:

| Tree (NP-only) | Count |
| --- | --- |
|(NP (NP=H (NNS=H )) (PP (IN=H ) (NP (NNP=H ))))| 44925|
|(NP (JJ ) (NNS=H ))| 39851|
|(NP (NNP ) (NNP ) (NNS=H ))| 33771|
|(NP (NNP ) (NNP=H ))| 33019|
|(NP (NP=H (CD=H )) (PP (IN=H ) (NP (NNP=H ))))| 26686|
|(NP (NP=H (JJ ) (NNS=H )) (PP (IN=H ) (NP (NNP=H ))))| 25541|
|(NP (NP=H (NNP=H )) (PP (IN=H ) (NP (NNP=H ))))| 25101|
|(NP (NNP=H ))| 22086|
|(NP (NP=H (CD ) (NNS=H )) (PP (IN=H ) (NP (NNP=H )))) | 20833|
|(NP (JJ ) (NN ) (NNS=H ))| 19723|

However there is 28426 different trees. First 100 covers 66% category names.

Statistics in ODS format:
* [All trees](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_all.csv?raw=true)
* [Trees classified as postive](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_ok.csv?raw=true)
* [Trees classified as negative](/structureddynamics/wikipedia-umbel/blob/master/category-parsing/data/tree_stats_error.csv?raw=true)

# Non-administrative categories

## Char statistics in category names (omitting letters)

`category-parsing$ ruby utils/chars_stats.rb -c parsed_with_heads.csv`

| Char | Category count | Sample |
| --- | --- | --- |
|   | 885242 | Malvaceae genera |
| 1 | 176680 | 1968 in Italian sport |
| 9 | 113447 | 1950 FIFA World Cup qualification |
| 0 | 80219 | 1810s in North America |
| 2 | 67335 | People from North 24 Parganas district |
| 8 | 61292 | 989 deaths |
| - | 45679 | British bomber aircraft 1920-1929 |
| 7 | 44407 | Energy infrastructure completed in 1937 |
| 6 | 40932 | 2026 in science |
| 5 | 37080 | 1952 establishments in Bulgaria |
| 3 | 35809 | Swiss civil aircraft 1930–1939 |
| 4 | 35206 | 1824 in South America |
| – | 16268 | Bangladesh–Qatar relations |
| ' | 12361 | Germany women's national football team matches |
| / | 11476 | Immediate step-children/Kutorginida |
| . | 9424 | Near East B.C. players |
| , | 4658 | Members of the Andhra Pradesh Legislature, 1985–89 |
| & | 1277 | Schickel & Ditmars buildings |
| ! | 297 | Tenchi Muyo! |
| : | 296 | Egyptian hieroglyphs: parts of birds |
| * | 150 | Grade II* listed buildings in Herefordshire |
| \ | 103 | \"Weird Al\" Yankovic audio samples |
| " | 103 | Harry \"Sweets\" Edison albums |
| ? | 85 | Are You Smarter Than a 5th Grader? |
| + | 83 | 2-8-2+2-8-2 locomotives |
| ’ | 24 | Foothill Owls men’s soccer players |
| ) | 22 | LSM(R)-401-class medium landing ships |
| ( | 21 | Benzo(c)thiophenes |
| ½ | 14 | 4ft 6½in gauge railways |
| ¼ | 12 | 10¼ inch gauge railways in England |
| ‘ | 11 | Tabi‘in |
| × | 11 | Men's 4 × 100 metre medley relay |
| ¾ | 5 | 1ft 10¾ in gauge railways in Wales |
| ¡ | 4 | ¡Forward albums |
| $ | 4 | Ty$ songs |
| ` | 4 | Al-Balqa` Applied University alumni |
| ° | 3 | Konono N°1 albums |
| § | 3 | 18 U.S.C. § 201 |
| ~ | 3 | L'Arc~en~Ciel albums |
| = | 3 | Juice=Juice |
| · | 2 | P·A·L albums |
| … | 2 | Pickin' On… series |
| ; | 1 | U;Nee albums |
| ¹ | 1 | Gen¹³ and DV8 characters |
| ³ | 1 | Gen¹³ and DV8 characters |
| ⅞ | 1 | 4ft 10⅞in gauge railways |

## Word statistics in category names

`category-parsing$ ruby utils/words_stats.rb -c parsed_with_heads.csv > words_stats`

| Word | Category count | Sample |
| --- | --- | --- |
| in | 328914 | Islam in Africa |
| of | 132395 | Marquesses of Northampton |
| the | 69942 | Jamaican emigrants to the Turks and Caicos Islands |
| by | 58021 | 740s disestablishments by country |
| County | 45524 | Roads in Jefferson County  |
| from | 36102 | People from Trujillo Alto  |
| People | 34008 | People from Tuscany |
| and | 33866 | News and talk radio stations in the United States |
| establishments | 29160 | 1822 establishments in India |
| albums | 25412 | Caspian albums |
| players | 21747 | Mobile Swamp Angels players |
| United | 21340 | 2003 in United States case law |
| States | 16552 | United States military reconnaissance aircraft 1960-1969 |
| football | 14831 | Portland State Vikings football players |
| people | 14508 | Norwegian people by ethnic or national origin |
| New | 13159 | Private elementary schools in New Jersey |
| to | 10925 | Permanent Representatives of the Gambia to the African Union |
| established | 10662 | Retail companies established in 1949 |
| South | 10467 | 1860s in South Carolina |
| American | 10232 | American bacteriologists |
| places | 9374 | Census-designated places in Connecticut |
| Immediate | 8896 | Immediate children/Salamandroidea |
| structures | 8491 | Buildings and structures in Fayette County  |
| University | 8327 | Loyola University New Orleans alumni |
| Populated | 8120 | Populated places in the Umzimvubu Local Municipality |
| Buildings | 8069 | Buildings and structures completed in 944 |
| stations | 7415 | São Paulo Metro stations |
| Films | 7268 | Films set in Lincolnshire |
| at | 7114 | Nations at the 2008 Summer Olympics |
| British | 6987 | British political media |
| National | 6845 | Theatres on the National Register of Historic Places in Wisconsin |
| television | 6828 | 1964 Australian television series debuts |
| songs | 6808 | Freddy Fender songs |
| descent | 6785 | Israeli people of Indian descent |
| disestablishments | 6541 | 2006 disestablishments in Washington |
| aircraft | 6419 | British attack aircraft |
| country | 6269 | 2002 in rugby league by country |
| completed | 6246 | Cultural infrastructure completed in 1909 |
| sport | 5985 | 1902 in British sport |
| North | 5861 | 1964 in North Vietnam |
| Republic | 5749 | Dominican Republic judoka |
| schools | 5715 | Middle schools in Michigan |
| buildings | 5655 | Grange buildings on the National Register of Historic Places |
| companies | 5651 | Publishing companies established in the 1830s |
| Kingdom | 5650 | 1820 in the United Kingdom |
| Geography | 5645 | Geography of Wells County  |
| War | 5638 | Buildings and structures in Germany destroyed during World War II |
| Province | 5477 | Counties of West Azarbaijan Province |
| Ambassadors | 5341 | Ambassadors of Senegal to France |
| season | 5290 | 2012 Atlantic Coast Conference football season |
| based | 5282 | Organisations based in Burundi |
| century | 5232 | Publishing companies established in the 18th century |
| deaths | 5163 | Disease-related deaths in Costa Rica |
| directed | 5107 | Films directed by Massimo Franciosa |
| attractions | 5094 | Visitor attractions in Claiborne County  |
| Education | 5084 | Education in Guilin |
| politicians | 5068 | Lebanese Communist Party politicians |
| Visitor | 5021 | Visitor attractions in Kent |

## Head finding methods

Description of [head finding methods](/structureddynamics/wikipedia-umbel/wiki/Category-parsing#wiki-head-nouns).

`ruby utils/stats_head_methods.rb data_for_stats.csv`

|  | Category count |
| --- | --- |
| Head method 6 | 916471 |
| Head method 5 | 616221 |
| Head method 4 | 639983 |
| Head method 3 | 639983 |
| Head method 2 | 917759 |
| Head method 1 | 917759 |
| Head method 0 | 849077 |
| Found 7 heads | 615778 |
| Found 6 heads | 16088 |
| Found 5 heads | 7797 |
| Found 4 heads | 217946 |
| Found 3 heads | 59182 |
| Found 2 heads | 972 |
| Found 1 heads | 20 |
| Found 0 heads | 1936 |
| All | 919719 |

## Syntactic trees

Second part is after removing prepositional phrases. Table shows unique trees.

| | Trees | Trees without content | Trees on phrase level | Trees | Trees without content | Trees on phrase level |
| --- | --- | --- | --- | --- | --- | --- |
| Count | 896675 | 17903 | 881 | 399010 | 6219 | 456 |

### Original trees

#### Trees

Unique syntactic trees are less because of removed brackets, e.g.

(ROOT(S=H(NP(JJSelected)(NNS=Hanniversaries))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))) - 120:
* Selected anniversaries (November 2006)
* Selected anniversaries (March 2009)
* Selected anniversaries (October 2004)
* Selected anniversaries (October 2008)
* Selected anniversaries (May 2006)

#### Trees without content

First 100 trees covers 73% categories.

(ROOT(S=H(NP(NP=H(NNS=H))(PP(IN=H)(NP(NNP=H))))(VP=H(VBP=H)(ADJP(JJ=H)))(.))) - 51037:
* People from Camelford
* Casinos in Ohio
* 1710s in Portugal
* Neighborhoods in Philadelphia, Pennsylvania
* People from Quetta

(ROOT(S=H(NP(JJ)(NNS=H))(VP=H(VBP=H)(ADJP(JJ=H)))(.))) - 38763:
* Unsane members
* Tree-class trawlers
* Canadian trampolinists
* Turkish-language journals
* Volcanic calderas

(ROOT(S=H(NP(NNP)(NNP=H))(VP=H(VBP=H)(ADJP(JJ=H)))(.))) - 33621:
* John Coltrane
* Ancient DNA (human)
* Kolding Municipality
* Taj Mahal
* Adair County, Oklahoma

(ROOT(S=H(NP(NNP)(NNP)(NNS=H))(VP=H(VBP=H)(ADJP(JJ=H)))(.))) - 30970:
* Workington Town coaches
* Eyre Methuen books
* Breaking Benjamin albums
* Evonne Hsu albums
* Campeonato Catarinense seasons

(ROOT(S=H(NP(NP=H(NNP=H))(PP(IN=H)(NP(NNP=H))))(VP=H(VBP=H)(ADJP(JJ=H)))(.))) - 27805:
* Education in Multan
* Industry in Norway
* Military of Burundi
* Schools in Moratuwa
* Golf in Turkey

#### Trees on phrase level

First 10 trees covers 96% categories.

(ROOT(S=H(NP(NP=H)(PP(NP)))(VP=H(ADJP)))) - 439403:
* 2003 establishments in Uruguay
* 1989 establishments in the United States
* Burials at Vercelli Cathedral
* Sport in Saratov
* 2009 in Chinese television

(ROOT(S=H(NP)(VP=H(ADJP)))) - 331467:
* Mozambican Roman Catholic bishops
* Ngāriki Kaiputahi
* Dream Evil albums
* Atari 2600
* Fictional crocodilians

(ROOT(S=H(NP(NP=H)(VP(PP(NP))))(VP=H(ADJP)))) - 46098:
* Plants described in 1975
* Buildings and structures completed in 1733
* Library buildings completed in 1974
* Songs written by Robert Lamm
* Animals described in 1934

(ROOT(S=H(NP(NP=H)(PP(NP(NP=H)(PP(NP)))))(VP=H(ADJP)))) - 37346:
* Ambassadors of Benin to Algeria
* 1995 in rugby league by club
* Deaths by firearm in Slovakia
* Burials at the Church of Saint Michael, Lüneburg
* Official seals of places in Arizona

(ROOT(S=H(NP(NP=H)(NP))(VP=H(ADJP)))) - 10813:
* South Carolina elections, 2001
* Lega Pro Seconda Divisione seasons
* UK MPs 1807–1812
* Miss USA 1989 delegates
* Military vehicles 1920–1929

### Trees with removed prepositional phrases

#### Trees

(ROOT(S=H(NP(NP=H(NNS=HPeople)))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))): 30074
* People from Smila
* People from Kunhegyes
* People from Vermont
* People from Taizhou, Jiangsu
* People from Preston County, West Virginia

(ROOT(S=H(NP(NP=H(JJPopulated)(NNS=Hplaces)))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))): 7191
* Populated places in Morona-Santiago Province
* Populated places in Santa Cruz Department (Bolivia)
* Populated places in Ključ
* Populated places in North Dakota with Native American majority populations
* Populated places in Sabirabad District

(ROOT(S=H(NP(NP=H(NNS=HBuildings)(CCand)(NNSstructures)))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))): 7138
* Buildings and structures by company
* Buildings and structures in Limpopo
* Buildings and structures in Drenthe
* Buildings and structures in Helmand Province
* Buildings and structures in Thousand Oaks, California

(ROOT(S=H(NP(NP=H(NNP=HGeography)))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))): 5620
* Geography of Turner County, South Dakota
* Geography of Dawson County, Georgia
* Geography of Aust-Agder
* Geography of Texas County, Oklahoma
* Geography of Neamţ County

(ROOT(S=H(NP(NP=H(NNS=HAmbassadors)))(VP=H(VBP=Hare)(ADJP(JJ=Hgood)))(..))): 5334
* Ambassadors of Ukraine to Austria
* Ambassadors of East Timor to South Korea
* Ambassadors of Iceland
* Ambassadors of Sierra Leone to Bulgaria
* Ambassadors of Turkmenistan to Turkey

#### Trees without content

First 100 trees covers 91% categories.

(ROOT(S=H(NP(NP=H(NNS=H)))(VP=H(VBP=H)(ADJP(JJ=H)))(.))): 129867
* People from Jiamusi
* Ambassadors of Austria to Mexico
* People by governorate in Jordan
* Establishments in Burma by century
* People from Remagen

(ROOT(S=H(NP(NP=H(NNP=H)))(VP=H(VBP=H)(ADJP(JJ=H)))(.))): 66952
* Badminton at the Island Games
* Handball at the 2011 Pan American Games
* Writers from Utah
* University of Mount Union
* Chamber of Deputies of Luxembourg elections

(ROOT(S=H(NP(NP=H(JJ)(NNS=H)))(VP=H(VBP=H)(ADJP(JJ=H)))(.))): 65324
* Visitor attractions in Hautes-Alpes
* Populated places in Todd County, Minnesota
* Visitor attractions in Heilongjiang
* High schools in Chicago, Illinois
* Cross-country skiers from Värmland

(ROOT(S=H(NP(NP=H(CD=H)))(VP=H(VBP=H)(ADJP(JJ=H)))(.))): 62371
* 1990 in radio
* 1891 in theatre
* 1978 in Somalia
* 1968 in London
* 1933 in the United States by state

(ROOT(S=H(NP(JJ)(NNS=H))(VP=H(VBP=H)(ADJP(JJ=H)))(.))): 38783
* Cornbugs albums
* Ramones members
* 1630s conflicts
* Australian films
* RoboCop comics

### Trees on phrase level

First 10 trees covers 98% categories.

(ROOT(S=H(NP(NP=H))(VP=H(ADJP)))): 489231
* Families from Texas
* European Parliament elections in Slovenia
* Interior ministers of Ghana
* Hindu temples in Kolkata
* Cement companies of China

(ROOT(S=H(NP)(VP=H(ADJP)))): 331832
* Exhibitionism
* Vacuum
* Manic Street Preachers albums
* British aircraft squadrons
* 1984 floods

(ROOT(S=H(NP(NP=H)(VP))(VP=H(ADJP)))): 49247
* Films directed by Renato Castellani
* Religious organizations established in 1833
* Residential buildings completed in 1944
* States and territories established in 1610
* Songs written by Brian Molko

(ROOT(S=H(NP(NP=H)(NP))(VP=H(ADJP)))): 10818
* Maine elections, 1858
* Deepwater Horizon oil spill
* Alabama elections, 1990
* South African attack aircraft 1990–1999
* Carlisle Indians football coaches

(ROOT(S=H(NP(NP))(VP=H(ADJP)))): 6380
* Maryland Terrapins men's basketball
* Norwegian Women's Cup seasons
* Arizona Wildcats men's basketball seasons
* People's Party (Dalmatia) politicians
* Cherry Poppin' Daddies albums