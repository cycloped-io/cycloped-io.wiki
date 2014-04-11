## Introduction

As a result of previous research efforts Structured Dynamics and Aleksander Pohl constructed manual mapping between:
* Wikipedia categories and Umbel concepts (SD)
* Wikipedia categories and Cyc concepts (APonl)

These mappings are used to validate the results of automatic mapping between Wikipedia categories
and Umbel types. They can also serve as an additional source of mappings, but the aim is to replace
any manually created resources with automatically created resources, so in the long perspective 
they should only be kept for reference. Still at present they are used to create the category-based 
type assignment for the Wikipedia articles.

## Cyc to Umbel mapping

Although these mappings are very close to each other, the problem is that there is no definitive mapping 
between current version of Cyc and Umbel. The problem stems from the fact, that although based on Cyc,
Umbel uses only English names as identifiers of Cyc concepts, why external IDs should have been used.
That's why we have to first [establish mappings between Cyc and Umbel](Mapping-between-Cyc-and-Umbel).

## OpenCyc

http://sw.opencyc.org/downloads/opencyc_owl_downloads_v4/opencyc-latest.owl.gz

Some Cyc mappings to Umbel ending with '_' (e.g. http://sw.opencyc.org/concept/Mx8Ngh4rwBtg95wpEbGdrcN5Y29ycB4rwUOJDJwpEbGdrcN5Y29ycA).

## Errors

| Cyc | Umbel | ? |
|-----|-------|---|
| SportSeason | SportsCompetition | Umbel: SportSeason |
| SportsCompetition | SportsCompetition | OK |

## Needs review?

| Cyc | Umbel | Existing Cyc term with the same name as Umbel | Existing Umbel term with the same name as Cyc |
|---|---|---|---|
| [:BelieverFn, :Homophobia](http://sw.opencyc.org/concept/Mx8Ngh4rwBtg95wpEbGdrcN5Y29ycB4rv2CgsJwpEbGdrcN5Y29ycA) | Homophobe | [Homophobe](http://sw.opencyc.org/2012/05/10/concept/en/Homophobe) |  |
| [:BelieverFn, :Sexism](http://sw.opencyc.org/concept/Mx8Ngh4rwBtg95wpEbGdrcN5Y29ycB4rwUOJDJwpEbGdrcN5Y29ycA) | Sexist | [Sexist](http://sw.opencyc.org/2012/05/10/concept/en/Sexist) |  |
| [:BelieverFn, :Xenophobia](http://sw.opencyc.org/concept/Mx8Ngh4rwBtg95wpEbGdrcN5Y29ycB4rvbVHJJwpEbGdrcN5Y29ycA) | Xenophobe | [Xenophobe](http://sw.opencyc.org/2012/05/10/concept/en/Xenophobe) |  |
| [:FlowerFn, :"Sunflower-Plant"](http://sw.opencyc.org/concept/Mx8Ngh4rwP17X5wpEbGdrcN5Y29ycB4rwP4AwpwpEbGdrcN5Y29ycA) | Sunflower | [Sunflower](http://sw.opencyc.org/2012/05/10/concept/en/Sunflower) |  |
| [:WoodFn, :AshTree](http://sw.opencyc.org/concept/Mx8Ngh4rvVio85wpEbGdrcN5Y29ycB4rvViyGJwpEbGdrcN5Y29ycA) | Ash | [Ash](http://sw.opencyc.org/2012/05/10/concept/en/Ash) |  |
| [Adjective-Gradable](http://sw.opencyc.org/concept/Mx4rvViAMZwpEbGdrcN5Y29ycA) | Adjective | [Adjective](http://sw.opencyc.org/2012/05/10/concept/en/Adjective) |  |
| [CRTDisplay](http://sw.opencyc.org/concept/Mx4rwPvIT5wpEbGdrcN5Y29ycA) | CathodeRayTube | [CathodeRayTube](http://sw.opencyc.org/2012/05/10/concept/en/CathodeRayTube) | CRTDisplay |
| [CellularRespiration-Aerobic](http://sw.opencyc.org/concept/Mx4rvVjMk5wpEbGdrcN5Y29ycA) | CellularRespiration | [CellularRespiration](http://sw.opencyc.org/2012/05/10/concept/en/CellularRespiration) |  |
| [EukaryoticChromosome](http://sw.opencyc.org/concept/Mx4rv5eB6ZwpEbGdrcN5Y29ycA) | Chromosome | [Chromosome](http://sw.opencyc.org/2012/05/10/concept/en/Chromosome) | EukaryoticChromosome |
| [Gamete-Mature](http://sw.opencyc.org/concept/Mx4rvfk5a5wpEbGdrcN5Y29ycA) | Gamete | [Gamete](http://sw.opencyc.org/2012/05/10/concept/en/Gamete) |  |
| [HumanImmunodeficiencyVirus](http://sw.opencyc.org/concept/Mx4rwPvQnZwpEbGdrcN5Y29ycA) | HIV | [HIV](http://sw.opencyc.org/2012/05/10/concept/en/HIV) | HumanImmunodeficiencyVirus |
| [SisterChromosomeMovesToPole-Mitosis](http://sw.opencyc.org/concept/Mx4rwIUHdZwpEbGdrcN5Y29ycA) | ChromosomeMovesToPole | [ChromosomeMovesToPole](http://sw.opencyc.org/2012/05/10/concept/en/ChromosomeMovesToPole) |  |
| [SportSeason](http://sw.opencyc.org/concept/Mx4rMZF1vrKQEd2AAAAhm0jtOQ) | SportsCompetition | [SportsCompetition](http://sw.opencyc.org/2012/05/10/concept/en/SportsCompetition) | SportSeason |

# SD mapping

This mapping uses relations "correspondsTo", which is not equivalent of "sameAs". Therefore mappings to Wikipedia categories, that are not in plural, were omitted - left 1356 mappings.

https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/SD_umbel_wiki_cyc_filtered.csv

# A. Pohl mapping

https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/wikipedia_category_cyc_mapping.csv

Count: 2028

# Validation of SD and A. Pohl mappings

Intersection of these manual mapping gives 765 entries. 66 among them are inconsistent:

| Cyc ID | Cyc name | SD | A.Pohl |
| --- | --- | --- | --- |
| Mx4rvViAkpwpEbGdrcN5Y29ycA | Person | People | People, Humans, Germanic peoples, Ancient peoples, Indigenous peoples |
| Mx4rwP3teJwpEbGdrcN5Y29ycA | Song-CW | Lullabies | Songs |
| Mx4rrPJDpCTfQdeS8IqP1a0lBw | PopulatedPlace | Settlements | Populated places |
| Mx4rvVix8ZwpEbGdrcN5Y29ycA | AdultFemaleHuman | Dames | Women, Dames |
| Mx4rvVjVT5wpEbGdrcN5Y29ycA | Organization | Organisations | Organizations |
| Mx4rvVkA9pwpEbGdrcN5Y29ycA | OlympicGames | Olympiads, Olympics | Olympics |
| Mx4rvViAGpwpEbGdrcN5Y29ycA | Competition | Contests | Competitions |
| Mx4rvuXm9JwpEbGdrcN5Y29ycA | Town | Townships | Towns, Townships |
| Mx4rwP4Gu5wpEbGdrcN5Y29ycA | PlantBLO | Plants | Flora |
| Mx4rvViADZwpEbGdrcN5Y29ycA | Event | Incidents | Events |
| Mx4rvVjiz5wpEbGdrcN5Y29ycA | Singer | Singers, Vocalists | Singers |
| Mx4rzefuqhraQdiadPWaPbbhRw | Historian | Historiographers | Historians |
| Mx4rvViMW5wpEbGdrcN5Y29ycA | Submarine | Submarines | Submarines, U-boats |
| Mx4rvVi8SJwpEbGdrcN5Y29ycA | Bird | Aves | Birds |
| Mx4rvVj-ypwpEbGdrcN5Y29ycA | Journalist | Reporters | Journalists, Columnists |
| Mx4rvVjp3ZwpEbGdrcN5Y29ycA | MusicalComposer | Composers | Composers, Cabaret composers |
| Mx4rvVjLMJwpEbGdrcN5Y29ycA | Lawyer | Barristers | Lawyers |
| Mx4rvVkFrJwpEbGdrcN5Y29ycA | Teacher | Teachers | Educators |
| Mx4rvVjkrpwpEbGdrcN5Y29ycA | LexicalWord | Affixes | Words, Business terms, Education-related terms |
| Mx4rvViPJpwpEbGdrcN5Y29ycA | Peninsula | Peninsulas, Spits | Peninsulas |
| Mx4rvVii2ZwpEbGdrcN5Y29ycA | PersonTypeByOccupation | Professions | Occupations |
| Mx4rwP1K_pwpEbGdrcN5Y29ycA | Trail | Footpaths, Trails | Trails |
| Mx4rwP3rCpwpEbGdrcN5Y29ycA | Winery | Vintners, Wineries | Wineries |
| Mx4rvvm9OJwpEbGdrcN5Y29ycA | Poem-CW | Poems | Poems, Bible verses |
| Mx4rvVj_zZwpEbGdrcN5Y29ycA | Chef | Cooks | Chefs |
| Mx4rvVjDcpwpEbGdrcN5Y29ycA | GroceryStore | Supermarkets | Supermarkets, Night markets |
| Mx4rvViJsZwpEbGdrcN5Y29ycA | Fable | Fables, Parables | Fairy tales, Fables, Parables |
| Mx4rvrjV7pwpEbGdrcN5Y29ycA | Archaeologist | Archeologists | Archaeologists |
| Mx4rvViOBJwpEbGdrcN5Y29ycA | StoneStuff | Stones | Rocks, Stones |
| Mx4rvVjVYZwpEbGdrcN5Y29ycA | Highway | Explosives, Expressways | Expressways, Parkways |
| Mx4rv153ZZwpEbGdrcN5Y29ycA | Gangster | Gangsters, Mobsters | Mobsters |
| Mx4rvViJj5wpEbGdrcN5Y29ycA | Bill-Currency | Banknotes | Banknotes, Notes |
| Mx4rxo_VAPHDEdaO6gABAkLVdg | Protocol | Rules | Protocols |
| Mx4rwQCRkZwpEbGdrcN5Y29ycA | CargoShip | Freighters | Cargo ships, Freighters |
| Mx4rW5BJaP00EdmAAAACs6M1uw | Weblog | Blogs, Weblogs | Blogs |
| Mx4rvgHzjJwpEbGdrcN5Y29ycA | Clown | Clouds, Clowns | Clowns |
| Mx4rwB-v7ZwpEbGdrcN5Y29ycA | PsychicAdviser | Clairvoyants, Psychics | Psychics |
| Mx4rvwPld5wpEbGdrcN5Y29ycA | Skateboarder | Skateboarders | Skateboarders, Speed skaters |
| Mx4rvVkHhpwpEbGdrcN5Y29ycA | CollegeFraternalGreekOrganization | Fraternities | Fraternities, Sororities |
| Mx4rvViN4ZwpEbGdrcN5Y29ycA | Physicist | Physicists | Physicists, Greek physicists |
| Mx4rlL5kmLrMEdaAAAACs6Mw3A | Prosecutor | Prosecutors | Prosecutors, District attorneys |
| Mx4rulqH1MkrEdmAAAACs6hRjg | EpicPoem-CW | Epics | Epic poems |
| Mx4rP9eqpiwaEdiUggAH6RYvSQ | BankRobber | Robbers | Bank robbers |
| Mx4r6mdgyNg6EdmAAACQJw5drg | GeneralElection | Elections | General elections |
| Mx4rvWN8eJwpEbGdrcN5Y29ycA | WorldWideWebClientProgram | Browsers | Web browsers, Browsers |
| Mx4rsCLgAscWEdmAAAACs6hRjg | Duet | Duets | Duos, Duets |
| Mx4rfG66qMsfEdmAAAACs6hRjg | Culture-Civilization | Civilizations | Cultures, Civilizations |
| Mx4rvgES8pwpEbGdrcN5Y29ycA | Dock | Wharves | Docks, Wharves |
| Mx4rLHhEAiBjEdiNYwACs6hnlQ | MuslimOrganization | Muslims | Islamic organizations |
| Mx4rvViTUZwpEbGdrcN5Y29ycA | ToxicSubstance | Poisons, Toxins | Toxins |
| Mx4rvVjvqJwpEbGdrcN5Y29ycA | Butcher | Buses, Butchers | Butchers |
| Mx4rqp8eojGUQdiE9aWWLkObVQ | Proverb | Proverbs | Proverbs, Sayings |
| Mx4rvVjQRJwpEbGdrcN5Y29ycA | CanineAnimal | Canids, Canines | Canines |
| Mx4rvVjZ7ZwpEbGdrcN5Y29ycA | Photograph | Photographs | Photographs, Publicity photographs |
| Mx4rwJi2PZwpEbGdrcN5Y29ycA | Outlaw | Criminals | Outlaws |
| Mx4rwIzUepwpEbGdrcN5Y29ycA | Pioneer | Pioneers | Innovators, Automotive pioneers |
| Mx4rvVjkGJwpEbGdrcN5Y29ycA | Nutritionist | Dietitians | Nutritionists |
| Mx4rvfdTwZwpEbGdrcN5Y29ycA | LandMine | Landmines | Land mines |
| Mx4rvViHS5wpEbGdrcN5Y29ycA | Crow | Crows | Blackbirds |
| Mx4rvViXQpwpEbGdrcN5Y29ycA | Virus | Virus, Viruses | Viruses |
| Mx4rvWQTspwpEbGdrcN5Y29ycA | Raven | Corvus, Ravens | Ravens |
| Mx4rvVjBaZwpEbGdrcN5Y29ycA | Cattle-Domestic | Cattle | Bovines |
| Mx4rv0p9e5wpEbGdrcN5Y29ycA | Quotation | Quotes | Quotations |
| Mx4rvVipxJwpEbGdrcN5Y29ycA | Opossum | Opossums, Possums | Opossums |
| Mx4r7UPPpMkuEdmAAAACs6hRjg | Colony-GeopoliticalEntity | Colonies | Colonies, Milesian colonies |
| Mx4rvVjjvpwpEbGdrcN5Y29ycA | University | Universities | National universities, Universities |

There are obvious mistakes, e.g. Highway - Explosives, Clown - Clouds.