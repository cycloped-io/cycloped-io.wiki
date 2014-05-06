We analyse mapping-based types from DBpedia:
* Mapping-based Types
* Mapping-based Types (Heuristic) - "Contains 3.4M additional triples of the form $object rdf:type $class that were generated using the heuristic described in Paulheim/Bizer: Type Inference on Noisy RDF Data (ISWC 2013). The estimated precision of those statements is 95%."

## Convert to Cyc

Some mappings are difficult to map to Cyc from UMBEL:

| DBpedia | UMBEL | Cyc |
| --- | --- | --- |
| Drug | DrugProduct | PharmaceuticalType |
| SoccerTournament | SoccerTournament | Tournament  |
| Locality | PopulatedLocally | AdministrativeDistrict |
| SubMunicipality | PopulatedPlacePart | AdministrativeDistrict |
| FrenchLocality | PopulatedLocality | AdministrativeDistrict |
| HistoricalPeriod | HistoricalPeriod | HistoricPeriod |
| TopicalConcept | TopicsCategories |  |
| Artwork | VisualWork-CW | VisualWork |
| ClassicalMusicComposition | MusicalCompostion-Classical | MusicalComposition-Classical (typo) |
| SiteOfSpecialScientificInterest | UNESCOWorldHeritageSite | UNESCOWorldHertitageSite (typo in Cyc) |
| WorldHeritageSite | UNESCOWorldHeritageSite | UNESCOWorldHertitageSite (typo in Cyc) |
| BoxingStyle | BoxingSport-CW |  |
| Depth | Depth |  |
| PeriodOfArtisticStyle | HistoricalPeriod | HistoricPeriod |
| ProtohistoricalPeriod | HistoricalPeriod | HistoricPeriod |
| ArtistDiscography | InformatonStore | InformationStore (typo) |

## Identify conflicts

For each article we check if its types are disjoint using OpenCyc.

### Results

| | Concepts with conflicts | Concepts with conflicts (only FirstOrderCollections) | All concepts |
| --- | --- | --- | --- |
| Mapping-based Types | 258848 | 30679 | 3243477 |
| Mapping-based Types (Heuristic) | 27169 | 4685 | 618842 |

Statistics shows occurrences of conflicting Cyc collection pairs, that are assigned to concepts:
* [Mapping-based Types](https://github.com/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/pair_conflicts.csv)
* [Mapping-based Types (Heuristic)](https://github.com/structureddynamics/wikipedia-umbel/blob/master/dbpedia-mapping/data/pair_conflicts_heuristic.csv)

Columns:
* Collection 1
* Collection 2
* how many articles have assigned Collection 1 and Collection 2
* relation (i.e. isa, typeGenls) between collections if exists

### Problems (some)

Wrong mapping:
* Single (619) should be mapped to SingleRecording-CW, not MusicSingle
* Infrastructure (426) should be mapped to InfrastructureProduct, not Facility_Construct
* Grape (553) maybe should be mapped to GrapeVine, not [:FruitFn, :GrapeVine]

typeGenls relations:
* typeGenls BiologicalSpecies Animal

Other:
* Person | RoyalFamily - RoyalFamily is set of Persons
* FictionalCharacter | Person - FictionalCharacter includes animals
* Cartoon | ConceptualWork - error in Cyc?
* AristocratTypeByTitle | Person - AristocratTypeByTitle is SecondOrderCollection, maybe Aristocrat
* Tournament | SportsEvent- Tournament is (GroupFn SportsEvent)
* Canal | NaturalThing - Canal is artificial
* Drink | Food - both genls to FoodOrDrink
* EukaryoticOrganism | [:FruitFn, :GrapeVine] - wrong mapping?
* CourtCase | WorkQuantity

### Problems (some) v.2

* SportsEvent and Tournament are disjoint
* Food should be mapped to FoodOrDrink (based on description)
* Building and Library-Organization are disjoint
* MusicalDrama is not ConceptualWork - wrong mapping?
* MassTransitSystem is disjoint with ConstructionArtifact, TravelRoute, InfrastructureProduct, Place
* WorkQuantity is disjoint with CourtCase-Appellate, CourtCase

Actual conflict in DBpedia:
* Canal and NaturalThing