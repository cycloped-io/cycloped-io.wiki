# Categories (including administrative)

* number of categories: 1 845 823
* number of categories with 0 pages and 0 subcategories: 769 453
* number of categories with >0 pages or >0 subcategories: 1 076 297
 * LIKE % stubs : 12 001
 * LIKE % articles : 37 832
 * LIKE % by % : 67 246
 * LIKE % in % : 33 9905
 * LIKE % of % : 170 827
 * REGEXP ^[0-9]{4}[^0-9] : 166 795


# Results for non-administrative categories

## Char statistics in category names (omitting letters)

`category-parsing$ ruby utils/chars_stats.rb -c parsed_with_heads.csv`

| Char | Category count | Sample |
| --- | --- | --- |
|   | 885242 | 1991 Japanese films |
| 1 | 176680 | Scottish football clubs 1968–69 season |
| 9 | 113447 | 1989 archaeological discoveries |
| 0 | 80219 | 1060s births |
| 2 | 67335 | Euroleague 2014–15 |
| 8 | 61292 | Conflicts in 1418 |
| - | 45679 | Bagasse-fired power stations in Uganda |
| 7 | 44407 | 1987 establishments in West Germany |
| 6 | 40932 | 1865 in economics |
| 5 | 37080 | Spanish civil aircraft 1950–1959 |
| 3 | 35809 | 1832 in Wales |
| 4 | 35206 | States and territories established in 1745 |
| – | 16268 | Belarus–Canada relations |
| ' | 12361 | Pluto's planethood |
| / | 11476 | Immediate children/Spionida |
| . | 9424 | Novels by John M. Ford |
| , | 4658 | United States Senate elections, 1874 |
| & | 1277 | Spier & Rohns buildings |
| ! | 297 | Yahoo! Games |
| : | 296 | Homicide: Life on the Street episodes |
| * | 150 | Grade II* listed buildings in the West Midlands |
| \ | 103 | Albums produced by Robert John \"Mutt\" Lange |
| " | 103 | University of Music and Theatre \"Felix Mendelssohn Bartholdy\" faculty |
| ? | 85 | Immediate children/Vampyromorphida/? |
| + | 83 | J Mascis + The Fog albums |
| ’ | 24 | L’Oréal-UNESCO Awards for Women in Science laureates |
| ) | 22 | LCI(L)-351-class large infantry landing craft |
| ( | 21 | F(x) songs |
| ½ | 14 | 5ft 2½in gauge railways in the United States |
| ¼ | 12 | 7¼ inch gauge railways in Luxembourg |
| ‘ | 11 | Tabi‘un favored by Shias |
| × | 11 | 4×400 metres relay at the IAAF World Indoor Championships |
| ¾ | 5 | 1ft 11¾ in gauge railways in Wales |
| ¡ | 4 | ¡Forward albums |
| $ | 4 | Ke$ha albums |
| ` | 4 | Al-Balqa` Applied University faculty |
| ° | 3 | Konono N°1 albums |
| § | 3 | 18 U.S.C. § 201 |
| ~ | 3 | L'Arc~en~Ciel |
| = | 3 | Juice=Juice songs |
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
| in | 328914 | French Culture in the Pittsburgh Area |
| YEAR_REGEXP | 182319 | 1850s in Peru |
| of | 132395 | Freshwater fish of Western New Guinea |
| the | 69942 | Airports in the Petersburg Census Area  |
| by | 58021 | Wimbledon Championship by year – Ladies' Singles |
| County | 45524 | Columbiana County  |
| from | 36102 | Basketball players from Missouri |
| People | 34008 | People from Changsha |
| and | 33866 | States and territories established in 1736 |
| establishments | 29160 | 21st-century establishments in Vermont |
| albums | 25412 | Sony BMG compilation albums |
| players | 21747 | OS X media players |
| United | 21340 | 1837 establishments in the United States |
| States | 16552 | Indoor American football teams in the United States |
| football | 14831 | 1951 Southeastern Conference football season |
| people | 14508 | Ottoman people of World War I |
| New | 13159 | 1979 establishments in New York |
| to | 10925 | Syrian emigrants to Australia |
| established | 10662 | Sports clubs established in 1878 |
| South | 10467 | 1891 elections in South America |
| American | 10232 | 1991 in American politics |
| places | 9374 | Populated places in Dakota County  |
| Immediate | 8896 | Immediate children/Pelagiidae |
| structures | 8491 | Buildings and structures in Alaska by borough |
| University | 8327 | National Taiwan University alumni |
| Populated | 8120 | Populated places established in the 5th millennium BC |
| Buildings | 8069 | Buildings and structures in Nonthaburi Province |
| stations | 7415 | Defunct local cable stations in the United States |
| Films | 7268 | Films directed by Deborah Kaplan |
| at | 7114 | Swimmers at the 1970 British Commonwealth Games |
| British | 6987 | British emigrants to Malawi |
| National | 6845 | National Register of Historic Places in Frederick County  |
| television | 6828 | Years in American television |
| songs | 6808 | Jennette McCurdy songs |
| descent | 6785 | Ukrainian people of Belarusian descent |
| disestablishments | 6541 | 1825 disestablishments |
| aircraft | 6419 | Romanian agricultural aircraft 1970–1979 |
| country | 6269 | 470s BC establishments by country |
| completed | 6246 | Houses completed in 1523 |
| sport | 5985 | 1984 in Bangladeshi sport |
| North | 5861 | 1568 in North America |
| Republic | 5749 | Expatriate footballers in Dominican Republic |
| schools | 5715 | Architecture schools in Kansas |
| buildings | 5655 | Apartment buildings in the United Kingdom |
| companies | 5651 | Manufacturing companies based in Kansas |
| Kingdom | 5650 | 1855 establishments in the United Kingdom |
| Geography | 5645 | Geography of New York by county |
| War | 5638 | World War II sites in Luxembourg |
| Province | 5477 | People from the Province of Matera |
| Ambassadors | 5341 | Ambassadors of Kosovo to the United States |
| season | 5290 | 2008–09 Southern Conference men's basketball season |
| based | 5282 | Video games based on films directed by Ridley Scott |
| century | 5232 | 19th century in Pennsylvania |
| deaths | 5163 | Drug-related deaths in Hawaii |
| directed | 5107 | Films directed by Béla Balogh |
| attractions | 5094 | Visitor attractions in Hedmark |
| Education | 5084 | Education in Yankton County  |
| politicians | 5068 | Nigerian politicians |
| Visitor | 5021 | Visitor attractions in Nowata County  |

## Number of words

| Number of words | Number of categories|
|----------------:|--------------------:|
| 1  | 9818 |
| 2  | 81599 |
| 3  | 144636 |
| **4**  | **164588** |
| 5  | 118677 |
| 6  | 62370 |
| 7  | 27496 |
| 8  | 10161 |
| 9  | 4192 |
| 10  | 2171 |
| 11  | 1169 |
| 12  | 595 |
| 13  | 336 |
| 14  | 103 |
| 15  | 24 |
| 16  | 9 |
| 17  | 4 |
| 18  | 2 |
| 21  | 1 |


## Head finding methods

Description of [head finding methods](/structureddynamics/wikipedia-umbel/wiki/Category-parsing#wiki-head-nouns).

`ruby utils/stats_head_methods.rb parsed_with_heads.csv.stats`

|  | Category count |
| --- | --- |
| Head method 6 | 916471 |
| Head method 5 | 654819 |
| Head method 4 | 676696 |
| Head method 3 | 676696 |
| Head method 2 | 917759 |
| Head method 1 | 917759 |
| Head method 0 | 848450 |
| Found 7 heads | 654128 |
| Found 6 heads | 14557 |
| Found 5 heads | 7684 |
| Found 4 heads | 180755 |
| Found 3 heads | 59674 |
| Found 2 heads | 965 |
| Found 1 heads | 20 |
| Found 0 heads | 1936 |
| All | 919719 |

### Not correctly identified head nouns

50k category names have not assigned head noun, because methods were inconsistent.

Table data looks little different - no peak at "Found 4 heads".

|  | Category count |
| --- | --- |
| Head method 6 | 48182 |
| Head method 5 | 23302 |
| Head method 4 | 44856 |
| Head method 3 | 44856 |
| Head method 2 | 48182 |
| Head method 1 | 48182 |
| Head method 0 | 39868 |
| Found 7 heads | 22971 |
| Found 6 heads | 14201 |
| Found 5 heads | 7684 |
| Found 4 heads | 3027 |
| Found 3 heads | 299 |
| Found 0 heads | 1936 |
| All | 50118 |

#### Word statistics in category names (with incorrectly identified heads)

| Word | Category count | Sample |
| --- | --- | --- |
| YEAR_REGEXP | 15721 | 1892 in the Faroe Islands |
| in | 14356 | 1998 in ski jumping |
| the | 9685 | Criticism of the official accounts of the September 11 attacks |
| of | 9417 | Fauna of the Balkans |
| and | 4583 | Media and communications in Enfield |
| relations | 3892 | United States–Caribbean relations |
| men's | 3557 | Salem International Tigers men's basketball players |
| United | 3408 | 2016 in the United States by state |
| basketball | 3329 | 1984–85 Big Eight Conference men's basketball season |
| football | 3310 | 1982–83 NCAA football bowl games |
| States | 3194 | Ornithology in the United States |
| by | 3192 | AfC submissions by date/16 May 2011 |
| season | 2873 | 1991–92 Southeastern Conference men's basketball season |
| albums | 1937 | A Day in the Life albums |
| at | 1840 | Water polo at the 2013 World Aquatics Championships |
| players | 1708 | Southwest Mississippi Bears football players |
| politics | 1608 | 1280 in politics |
| University | 1568 | University of Limoges alumni |
| alumni | 1537 | Metropolitan University of Educational Sciences alumni |
| clubs | 1518 | Thai football clubs 2009 season |
| women's | 1400 | Galatasaray women's basketball players |
| international | 1394 | 818 in international relations |
| sports | 1326 | 1989 in Romanian sports |
| politicians | 1267 | Republic of China politicians from Qinghai |
| AfC | 1201 | AfC submissions by date/30 July 2012 |
| submissions | 1201 | AfC submissions by date/11 November 2012 |
| National | 1185 | Order of National Security Merit members |
| live | 995 | Plan 9 Records live albums |
| coaches | 987 | Providence Friars men's ice hockey coaches |
| for | 985 | College for Creative Studies alumni |

#### Char statistics (omitting letters) in category names (with incorrectly identified heads) 

| Char | Category count | Sample |
| --- | --- | --- |
|   | 48180 | Western Australian Institute of Sport alumni |
| 1 | 14404 | 1960 in French Cameroons |
| – | 9156 | American military personnel killed in the Philippine–American War |
| 9 | 8899 | Association football clubs 1952 season |
| 2 | 8090 | 2012 The Summit League baseball season |
| 0 | 7954 | 1901–02 FA Cup |
| ' | 6360 | Populated places in the Southern Nations , and People's Region |
| 8 | 5017 | 1855 in the United States |
| 3 | 3823 | 358 |
| 7 | 3823 | Manitoba general election, 2007 results by riding |
| 6 | 3572 | 976 in international relations |
| 4 | 3388 | 1994–95 Pacific-10 Conference men's basketball season |
| 5 | 3313 | 1235 |
| - | 1427 | Université du Québec en Abitibi-Témiscamingue alumni |
| / | 1285 | AfC submissions by date/13 June 2011 |
| , | 585 | New York City mayoral candidates, 2013 |
| . | 433 | United States Article I federal judges appointed by Chester A. Arthur |
| & | 346 | Law & Order: Trial by Jury characters |
| : | 272 | Egyptian hieroglyphs: agriculture-crafts-and-professions |
| * | 126 | Grade II* listed buildings in Northumberland |
| ! | 78 | Oi! video albums |
| \ | 77 | Songs written by Steven \"Lenky\" Marsden |
| " | 77 | University of Music and Theatre \"Felix Mendelssohn Bartholdy\" faculty |
| ) | 19 | 501(c)(3) nonprofit organizations |
| ( | 18 | Bis(trimethylsilyl)amides |
| + | 17 | Albums certified diamond+gold by the Asociación Mexicana de Productores de Fonogramas y Videogramas |
| ? | 14 | Delirious? songs |
| ½ | 7 | 4ft 6½in gauge railways in Scotland |
| ‘ | 6 | Taba‘ at-Tabi‘in hadith narrators |
| ¾ | 5 | 1ft 10¾ in gauge railways in Wales |
| × | 5 | Women's 4 × 100 metre freestyle relay |
| ’ | 3 | Patriarchs of Kiev and All Rus’ - Ukraine |
| … | 2 | I'm a Celebrity…Get Me out of Here! contestants |
| ° | 2 | Konono N°1 albums |
| ¡ | 2 | ¡All-Time Quarterback! albums |
| ; | 1 | U;Nee albums |
| ~ | 1 | L'Arc~en~Ciel albums |


## Syntactic trees

Table shows unique trees, where:
* **tree** is the exact parsing tree of the category name
* **tree type** is the parsing tree of the category name where content words are removed (only types
  of structures are kept)
* **tree surface** is the first level of the tree (structure of phrases)

|  | Trees | Tree types | Tree surfaces | 
| --- | --- | --- | --- |
| All | 896675 | 18557 | 881 | 
| With removed prep. phrase | 399010 | 6462 | 456 |

Below are tree statistics without prepositional phrases:

|  | Trees | Tree types | Tree surfaces | 
| --- | --- | --- | --- |
| With correctly found head | 372058 | 3022 | 212 |
| Without found head (inconsistent) | 30344 | 3577 | 318 |

### Original trees

#### Trees

The number of unique syntactic trees is less than the number of categories 
because parentheses were removed, e.g.

(NP(JJSelected)(NNS=Hanniversaries)) - 120:
* Selected anniversaries (November 2006)
* Selected anniversaries (March 2009)
* Selected anniversaries (October 2004)
* Selected anniversaries (October 2008)
* Selected anniversaries (May 2006)

#### Tree types

First 100 trees cover 73% categories.

(NP(NP=H(NNS=H))(PP(IN=H)(NP(NNP=H)))) - 51037:
* People from Camelford
* Casinos in Ohio
* 1710s in Portugal
* Neighborhoods in Philadelphia, Pennsylvania
* People from Quetta

(NP(JJ)(NNS=H)) - 38763:
* Unsane members
* Tree-class trawlers
* Canadian trampolinists
* Turkish-language journals
* Volcanic calderas

(NP(NNP)(NNP=H)) - 33621:
* John Coltrane
* Ancient DNA (human)
* Kolding Municipality
* Taj Mahal
* Adair County, Oklahoma

(NP(NNP)(NNP)(NNS=H)) - 30970:
* Workington Town coaches
* Eyre Methuen books
* Breaking Benjamin albums
* Evonne Hsu albums
* Campeonato Catarinense seasons

(NP(NP=H(NNP=H))(PP(IN=H)(NP(NNP=H)))) - 27805:
* Education in Multan
* Industry in Norway
* Military of Burundi
* Schools in Moratuwa
* Golf in Turkey

#### Tree surfaces

First 10 trees cover 96% categories.

(NP(NP=H)(PP(NP))) - 439403:
* 2003 establishments in Uruguay
* 1989 establishments in the United States
* Burials at Vercelli Cathedral
* Sport in Saratov
* 2009 in Chinese television

(NP) - 331467:
* Mozambican Roman Catholic bishops
* Ngāriki Kaiputahi
* Dream Evil albums
* Atari 2600
* Fictional crocodilians

(NP(NP=H)(VP(PP(NP)))) - 46098:
* Plants described in 1975
* Buildings and structures completed in 1733
* Library buildings completed in 1974
* Songs written by Robert Lamm
* Animals described in 1934

(NP(NP=H)(PP(NP(NP=H)(PP(NP))))) - 37346:
* Ambassadors of Benin to Algeria
* 1995 in rugby league by club
* Deaths by firearm in Slovakia
* Burials at the Church of Saint Michael, Lüneburg
* Official seals of places in Arizona

(NP(NP=H)(NP)) - 10813:
* South Carolina elections, 2001
* Lega Pro Seconda Divisione seasons
* UK MPs 1807–1812
* Miss USA 1989 delegates
* Military vehicles 1920–1929

### Trees with removed prepositional phrases

#### Trees

(NP(NP=H(NNS=HPeople))): 30074
* People from Smila
* People from Kunhegyes
* People from Vermont
* People from Taizhou, Jiangsu
* People from Preston County, West Virginia

(NP(NP=H(JJPopulated)(NNS=Hplaces))): 7191
* Populated places in Morona-Santiago Province
* Populated places in Santa Cruz Department (Bolivia)
* Populated places in Ključ
* Populated places in North Dakota with Native American majority populations
* Populated places in Sabirabad District

(NP(NP=H(NNS=HBuildings)(CCand)(NNSstructures))): 7138
* Buildings and structures by company
* Buildings and structures in Limpopo
* Buildings and structures in Drenthe
* Buildings and structures in Helmand Province
* Buildings and structures in Thousand Oaks, California

(NP(NP=H(NNP=HGeography))): 5620
* Geography of Turner County, South Dakota
* Geography of Dawson County, Georgia
* Geography of Aust-Agder
* Geography of Texas County, Oklahoma
* Geography of Neamţ County

(NP(NP=H(NNS=HAmbassadors))): 5334
* Ambassadors of Ukraine to Austria
* Ambassadors of East Timor to South Korea
* Ambassadors of Iceland
* Ambassadors of Sierra Leone to Bulgaria
* Ambassadors of Turkmenistan to Turkey

#### Tree types

First 100 trees covers 91% categories.

(NP(NP=H(NNS=H))): 129867
* People from Jiamusi
* Ambassadors of Austria to Mexico
* People by governorate in Jordan
* Establishments in Burma by century
* People from Remagen

(NP(NP=H(NNP=H))): 66952
* Badminton at the Island Games
* Handball at the 2011 Pan American Games
* Writers from Utah
* University of Mount Union
* Chamber of Deputies of Luxembourg elections

(NP(NP=H(JJ)(NNS=H))): 65324
* Visitor attractions in Hautes-Alpes
* Populated places in Todd County, Minnesota
* Visitor attractions in Heilongjiang
* High schools in Chicago, Illinois
* Cross-country skiers from Värmland

(NP(NP=H(CD=H))): 62371
* 1990 in radio
* 1891 in theatre
* 1978 in Somalia
* 1968 in London
* 1933 in the United States by state

(NP(JJ)(NNS=H)): 38783
* Cornbugs albums
* Ramones members
* 1630s conflicts
* Australian films
* RoboCop comics

### Tree surfaces

First 10 trees covers 98% categories.

(NP(NP=H)): 489231
* Families from Texas
* European Parliament elections in Slovenia
* Interior ministers of Ghana
* Hindu temples in Kolkata
* Cement companies of China

(NP): 331832
* Exhibitionism
* Vacuum
* Manic Street Preachers albums
* British aircraft squadrons
* 1984 floods

(NP(NP=H)(VP)): 49247
* Films directed by Renato Castellani
* Religious organizations established in 1833
* Residential buildings completed in 1944
* States and territories established in 1610
* Songs written by Brian Molko

(NP(NP=H)(NP)): 10818
* Maine elections, 1858
* Deepwater Horizon oil spill
* Alabama elections, 1990
* South African attack aircraft 1990–1999
* Carlisle Indians football coaches

(NP(NP)): 6380
* Maryland Terrapins men's basketball
* Norwegian Women's Cup seasons
* Arizona Wildcats men's basketball seasons
* People's Party (Dalmatia) politicians
* Cherry Poppin' Daddies albums