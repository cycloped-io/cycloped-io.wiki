We analyse mapping-based types from DBpedia:
* Mapping-based Types
* Mapping-based Types (Heuristic) - "Contains 3.4M additional triples of the form $object rdf:type $class that were generated using the heuristic described in Paulheim/Bizer: Type Inference on Noisy RDF Data (ISWC 2013). The estimated precision of those statements is 95%."

## Convert to Cyc

Some mappings are difficult to map to Cyc from UMBEL:
| DBpedia | UMBEL | Cyc |
| --- | --- | --- |
| Drug | DrugProduct |  |
| SoccerTournament | SoccerTournament |  |
| Locality | PopulatedLocally | GeographicalRegion? |

## Identify conflicts

For each article we check if its types are disjoint using OpenCyc.

### Results

| | Concepts with conflicts | All concepts |
| --- | --- | --- |
| Mapping-based Types | 477310 | 3243477 |
| Mapping-based Types (Heuristic) | 52148 | 618842 |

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
* Eukaryote should be mapped to EukaryoticOrganism, not EukaryoticCell
* Album should be mapped to Album-CW, not Album-IBO
* Single should be mapped to SingleRecording-CW, not MusicSingle
* TelevisionShow should be mapped to TVShow-CW, not TVShow-IBT
* Infrastructure should be mapped to InfrastructureProduct, not Facility_Construct

typeGenls relations:
* typeGenls BiologicalSpecies Animal

Other:
* Person | RoyalFamily - RoyalFamily is set of Persons
* FictionalCharacter | Person - FictionalCharacter includes animals
* Cartoon | ConceptualWork - error in Cyc?