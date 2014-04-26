We analyse mapping-based types from DBpedia:
* Mapping-based Types
* Mapping-based Types (Heuristic) - "Contains 3.4M additional triples of the form $object rdf:type $class that were generated using the heuristic described in Paulheim/Bizer: Type Inference on Noisy RDF Data (ISWC 2013). The estimated precision of those statements is 95%."

## Identify conflicts

For each article we check if its types are disjoint using OpenCyc.

### Results

| | Concepts with conflicts | All concepts |
| --- | --- | --- |
| Mapping-based Types | 477310 | 3243477 |
| Mapping-based Types (Heuristic) | 52148 | 618842 |

### Problems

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

#### Mapping-based Types pair conflicts

| Term 1 | Term 2 | Count | Description |
| --- | --- | --- | --- |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 222093 | DISJOINT, JOINT typeGenls |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 165476 | DISJOINT, JOINT typeGenls |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 165476 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 116371 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 116371 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Insect:Mx4rvVi495wpEbGdrcN5Y29ycA | 75420 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Insect:Mx4rvVi495wpEbGdrcN5Y29ycA | 75420 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Plant:Mx4rvVjG4ZwpEbGdrcN5Y29ycA | 47011 | DISJOINT, JOINT typeGenls |
| MusicSingle:Mx4rwF4to5wpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 41763 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | MusicSingle:Mx4rwF4to5wpEbGdrcN5Y29ycA | 41763 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Mollusk:Mx4rvVjvjpwpEbGdrcN5Y29ycA | 27275 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Mollusk:Mx4rvVjvjpwpEbGdrcN5Y29ycA | 27275 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | TVShow-IBT:Mx4rvlNpdJwpEbGdrcN5Y29ycA | 25629 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Roadway:Mx4rvyNjbZwpEbGdrcN5Y29ycA | 17870 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Fish:Mx4rvVjfU5wpEbGdrcN5Y29ycA | 16033 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Fish:Mx4rvVjfU5wpEbGdrcN5Y29ycA | 16033 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | RoyalFamily:Mx4roVE_1PrXEdmAAAACs6M1uw | 14336 | DISJOINT |
| Bird:Mx4rvVi8SJwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 12520 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Bird:Mx4rvVi8SJwpEbGdrcN5Y29ycA | 12520 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | 11695 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | 11695 | DISJOINT |
| FictionalCharacter:Mx4rwHKvgpwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 10916 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Fungus:Mx4rvViZCZwpEbGdrcN5Y29ycA | 8739 | DISJOINT, JOINT typeGenls |
| Amphibian:Mx4rvVjgJJwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 6894 | DISJOINT |
| Amphibian:Mx4rvVjgJJwpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 6894 | DISJOINT, JOINT typeGenls |
| Cartoon:Mx4rv3sEL5wpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 6769 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Reptile:Mx4rvVjyMJwpEbGdrcN5Y29ycA | 5408 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Reptile:Mx4rvVjyMJwpEbGdrcN5Y29ycA | 5408 | DISJOINT |
| CartoonCharacter:Mx4rv16oEJwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 5215 | DISJOINT |
| SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | TennisTournament:Mx4rv0ThwJwpEbGdrcN5Y29ycA | 3864 | DISJOINT |
| Anime:Mx4rwUcs75wpEbGdrcN5Y29ycA | Cartoon:Mx4rv3sEL5wpEbGdrcN5Y29ycA | 3797 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Graphic-VisualIBT:Mx4ryB9y9GEPEdqAAAACs71DGQ | 3412 | DISJOINT |
| Bridge:Mx4rvgD1IZwpEbGdrcN5Y29ycA | Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | 3259 | DISJOINT |
| OlympicGames:Mx4rvVkA9pwpEbGdrcN5Y29ycA | SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | 3126 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 3118 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 3118 | DISJOINT |
| Arachnid:Mx4rvVifK5wpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 3109 | DISJOINT, JOINT typeGenls |
| Arachnid:Mx4rvVifK5wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 3109 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 2988 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 2988 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | FloweringPlant:Mx4rvVjHa5wpEbGdrcN5Y29ycA | 2596 | DISJOINT, JOINT typeGenls |
| CourtCase-Appellate:Mx4rlgJe1PeLEdyAAAACs6hbjw | WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg | 2479 | DISJOINT |
| CourtCase:Mx4rhvQ6SIDLQdeVyO222GNvJQ | LearnedActivityType:Mx4rvm8XOpwpEbGdrcN5Y29ycA | 2479 | DISJOINT, ISA, JOINT typeGenls |
| CourtCase:Mx4rhvQ6SIDLQdeVyO222GNvJQ | WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg | 2479 | DISJOINT |
| CourtCase-Appellate:Mx4rlgJe1PeLEdyAAAACs6hbjw | LearnedActivityType:Mx4rvm8XOpwpEbGdrcN5Y29ycA | 2479 | DISJOINT, ISA, JOINT typeGenls |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA - WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg |
| IntelligentAgentActivity:Mx4rGGsQIeqUEdqTjAACs6hPlA - WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg |
| AtLeastPartiallyMentalEvent:Mx4rvViGFZwpEbGdrcN5Y29ycA - WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg |
| LearnedActivityType:Mx4rvm8XOpwpEbGdrcN5Y29ycA | WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg | 2479 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | TVCharacter:Mx4rwP_Pk5wpEbGdrcN5Y29ycA | 2408 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Railway:Mx4rvVi-lJwpEbGdrcN5Y29ycA | 2385 | DISJOINT |
| Crustacean:Mx4rvVizJ5wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 2374 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Crustacean:Mx4rvVizJ5wpEbGdrcN5Y29ycA | 2374 | DISJOINT, JOINT typeGenls |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | MassTransitSystem:Mx4rD0_fJHs6QdeQXMtf4V-X7A | 1437 | DISJOINT |
| MassTransitSystem:Mx4rD0_fJHs6QdeQXMtf4V-X7A | TravelRoute:Mx4r7k80XssQEdmAAAACs6hRjg | 1437 | DISJOINT |
| MassTransitSystem:Mx4rD0_fJHs6QdeQXMtf4V-X7A | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1437 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | MassTransitSystem:Mx4rD0_fJHs6QdeQXMtf4V-X7A | 1437 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Game:Mx4rvkS9GZwpEbGdrcN5Y29ycA | 1276 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | MusicalDrama:Mx4rwQrrzZwpEbGdrcN5Y29ycA | 1198 | DISJOINT |
| ChemicalSubstanceType:Mx4rvVjNlZwpEbGdrcN5Y29ycA | Mineral:Mx4rwQCJAJwpEbGdrcN5Y29ycA | 1140 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Fern:Mx4rvViiSJwpEbGdrcN5Y29ycA | 833 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Conifer:Mx4rvVihh5wpEbGdrcN5Y29ycA | 720 | DISJOINT, JOINT typeGenls |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | Library-Organization:Mx4rvVjknJwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 708 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | Library-Organization:Mx4rvVjknJwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | 708 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 708 | DISJOINT |
| Drink:Mx4rvVj0CJwpEbGdrcN5Y29ycA | Food:Mx4rvVi9i5wpEbGdrcN5Y29ycA | 697 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | RestaurantSpace:Mx4rvVkHsJwpEbGdrcN5Y29ycA | 623 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Tunnel:Mx4rwO2abpwpEbGdrcN5Y29ycA | 558 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Moss:Mx4rvVijT5wpEbGdrcN5Y29ycA | 384 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | GreenAlgae:Mx4rKyUGyBdHSzmXG1Zsj5E_Tw | 356 | DISJOINT, JOINT typeGenls |
| Bacterium:Mx4rvVjU-5wpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 352 | DISJOINT, JOINT typeGenls |
| FloweringPlant:Mx4rvVjHa5wpEbGdrcN5Y29ycA | [:FruitFn, :GrapeVine]:Mx8Ngh4rvVipdpwpEbGdrcN5Y29ycB4rvVixlpwpEbGdrcN5Y29ycA | 349 | DISJOINT |
| Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA - [:FruitFn, :GrapeVine]:Mx8Ngh4rvVipdpwpEbGdrcN5Y29ycB4rvVixlpwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | [:FruitFn, :GrapeVine]:Mx8Ngh4rvVipdpwpEbGdrcN5Y29ycB4rvVixlpwpEbGdrcN5Y29ycA | 349 | DISJOINT |
| Plant:Mx4rvVjG4ZwpEbGdrcN5Y29ycA | [:FruitFn, :GrapeVine]:Mx8Ngh4rvVipdpwpEbGdrcN5Y29ycB4rvVixlpwpEbGdrcN5Y29ycA | 349 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 269 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | NaturalThing:Mx4rvn7CU5wpEbGdrcN5Y29ycA | 269 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 178 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Cycad:Mx4rvVigPZwpEbGdrcN5Y29ycA | 173 | DISJOINT, JOINT typeGenls |
| Archaea:Mx4rwBefgpwpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 171 | DISJOINT, JOINT typeGenls |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | RoadwayJunction:Mx4rwQzH5ZwpEbGdrcN5Y29ycA | 120 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | LycophytinaSubdivision:Mx4rvVkKwpwpEbGdrcN5Y29ycA | 89 | DISJOINT, JOINT typeGenls |
| SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | WomensTennisAssociationTournament:Mx4rshgRcLWXEd2AAAAhm0vLxw | 59 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | GnetopsidaClass:Mx4rvVj1WpwpEbGdrcN5Y29ycA | 28 | DISJOINT, JOINT typeGenls |
| Project:Mx4rvViqMpwpEbGdrcN5Y29ycA | WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg | 20 | DISJOINT |
| ResearchProject:Mx4rvVip8JwpEbGdrcN5Y29ycA | WorkQuantity:Mx4rnxbxgLq-EdqAAACQJw5drg | 20 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Ginkgo:Mx4rvViDFJwpEbGdrcN5Y29ycA | 5 | DISJOINT, JOINT typeGenls |

#### Mapping-based Types (Heuristic) pair conflicts

| Term 1 | Term 2 | Count | Description |
| --- | --- | --- | --- |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 31869 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 31864 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 13606 | DISJOINT, JOINT typeGenls |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 12810 | DISJOINT, JOINT typeGenls |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 12810 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 3333 | DISJOINT |
| Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 3276 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 3177 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | 3154 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Railway:Mx4rvVi-lJwpEbGdrcN5Y29ycA | 1627 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | 1460 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 1460 | DISJOINT, JOINT typeGenls |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 1460 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | 1460 | DISJOINT |
| OlympicGames:Mx4rvVkA9pwpEbGdrcN5Y29ycA | SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | 963 | DISJOINT |
| MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 950 | DISJOINT |
| Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 946 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | RoyalFamily:Mx4roVE_1PrXEdmAAAACs6M1uw | 340 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Plant:Mx4rvVjG4ZwpEbGdrcN5Y29ycA | 164 | DISJOINT, JOINT typeGenls |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 150 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 91 | DISJOINT |
| Automobile:Mx4rvViVwZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 75 | DISJOINT |
| MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 53 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 38 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 34 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 34 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 31 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 31 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 28 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | NaturalThing:Mx4rvn7CU5wpEbGdrcN5Y29ycA | 28 | DISJOINT |
| SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 26 | DISJOINT |
| SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 23 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Roadway:Mx4rvyNjbZwpEbGdrcN5Y29ycA | 20 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 19 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | ComputerLanguage:Mx4rv36oXZwpEbGdrcN5Y29ycA | 19 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | SoftwareObject:Mx4rwIlbF5wpEbGdrcN5Y29ycA | 18 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | SoftwareObject:Mx4rwIlbF5wpEbGdrcN5Y29ycA | 17 | DISJOINT |
| ComputerLanguage:Mx4rv36oXZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 17 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 17 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | 15 | DISJOINT |
| Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 14 | DISJOINT |
| Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 14 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 13 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 13 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | TVShow-IBT:Mx4rvlNpdJwpEbGdrcN5Y29ycA | 12 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 12 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 12 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 11 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 11 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 10 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 9 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | RadioStation-Organization:Mx4rvVjvzZwpEbGdrcN5Y29ycA | 9 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | 8 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 8 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 7 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 7 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 7 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 6 | DISJOINT |
| EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | 6 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 6 | DISJOINT, JOINT typeGenls |
| ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 6 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 6 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 5 | DISJOINT, JOINT typeGenls |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Artery:Mx4rvVjknZwpEbGdrcN5Y29ycA | Nerve:Mx4rwP3lkpwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | 5 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 4 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 4 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 4 | DISJOINT, JOINT typeGenls |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 4 | DISJOINT, JOINT typeGenls |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Event:Mx4rvViADZwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 4 | DISJOINT |
| GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 4 | DISJOINT |
| GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 4 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 4 | DISJOINT |
| MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | Scientist:Mx4rvVj755wpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | Scientist:Mx4rvVj755wpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Scientist:Mx4rvVj755wpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 3 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 3 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA - Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA - RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Language:Mx4rvVj0iZwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 3 | DISJOINT |
| Language:Mx4rvVj0iZwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | Language:Mx4rvVj0iZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Currency:Mx4rvVjMQpwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 3 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Currency:Mx4rvVjMQpwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 3 | DISJOINT |
| SportsEvent:Mx4rvVjzBJwpEbGdrcN5Y29ycA | SportsLeague:Mx4rvVjbp5wpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 3 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MilitaryPerson:Mx4rvVjvBZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MilitaryOrganization:Mx4rvVjx75wpEbGdrcN5Y29ycA | MilitaryPerson:Mx4rvVjvBZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Event:Mx4rvViADZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Event:Mx4rvViADZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 2 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Event:Mx4rvViADZwpEbGdrcN5Y29ycA | SportsLeague:Mx4rvVjbp5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | GeopoliticalEntity:Mx4rvVjl2pwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| AdministrativeDistrict:Mx4rbFoHaMb1EdmAAAACs6hRjg | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| AdministrativeDistrict:Mx4rbFoHaMb1EdmAAAACs6hRjg | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| GeopoliticalEntity:Mx4rvVjl2pwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 2 | DISJOINT, JOINT typeGenls |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 2 | DISJOINT, JOINT typeGenls |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Color:Mx4rr19QJHStEdaAAACgyZzFrg | 2 | DISJOINT, JOINT typeGenls |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 2 | DISJOINT |
| MilitaryOrganization:Mx4rvVjx75wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 2 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MuseumStructure:Mx4rvWEnjpwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 2 | DISJOINT |
| EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 2 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 2 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 2 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Currency:Mx4rvVjMQpwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| MuseumStructure:Mx4rvWEnjpwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 2 | DISJOINT |
| Roadway:Mx4rvyNjbZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| GeneralManager-SportsTeam:Mx4rvVj7uZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 2 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Island:Mx4rvVi7OZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Island:Mx4rvVi7OZwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Island:Mx4rvVi7OZwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | RadioStation-Organization:Mx4rvVjvzZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| NaturalThing:Mx4rvn7CU5wpEbGdrcN5Y29ycA | Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | Event:Mx4rvViADZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| NaturalThing:Mx4rvn7CU5wpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | MuseumStructure:Mx4rvWEnjpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MuseumStructure:Mx4rvWEnjpwpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Building:Mx4rvVj7KJwpEbGdrcN5Y29ycA | TelevisionStation:Mx4rwQCRppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Mountain:Mx4rvVjODZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Mountain:Mx4rvVjODZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | School-AcademicOrganization:Mx4r3np2ODTxEdqAAAAH6RYvSQ | 1 | DISJOINT |
| ConstructionArtifact:Mx4rvVidpZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Facility-Construct:Mx4rv51bpZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Railway:Mx4rvVi-lJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | SalesActivity:Mx4rvViP0pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | ViticulturalDomain:Mx4rvjsm2ZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Event:Mx4rvViADZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ElectedOfficial:Mx4r1PJrHNViQdaf4KqKrwDfPQ | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| City:Mx4rvVjnZ5wpEbGdrcN5Y29ycA - Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | City:Mx4rvVjnZ5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA - Village:Mx4rv33BppwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Color:Mx4rr19QJHStEdaAAACgyZzFrg | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT, JOINT typeGenls |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Color:Mx4rr19QJHStEdaAAACgyZzFrg | 1 | DISJOINT, JOINT typeGenls |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | RocketPropelledTransportationDevice:Mx4rwQwoMJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | RocketPropelledTransportationDevice:Mx4rwQwoMJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| City:Mx4rvVjnZ5wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AdministrativeDistrict:Mx4rbFoHaMb1EdmAAAACs6hRjg | Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | GeopoliticalEntity:Mx4rvVjl2pwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | City:Mx4rvVjnZ5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Agent-Generic:Mx4rvsaaeJwpEbGdrcN5Y29ycA | Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Canal:Mx4rvVjzcZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | Currency:Mx4rvVjMQpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Village:Mx4rv33BppwpEbGdrcN5Y29ycA | ViticulturalDomain:Mx4rvjsm2ZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | SportsLeague:Mx4rvVjbp5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | Sport:Mx4rwPySLpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Action:Mx4rvVioQZwpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Currency:Mx4rvVjMQpwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Astronaut:Mx4rvViddZwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AirTransportationVehicle:Mx4rz9o1UoVbQdeGXJ2yLxG0_A | Astronaut:Mx4rvViddZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | 1 | DISJOINT, JOINT typeGenls |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Band-MusicGroup:Mx4rvgEZGJwpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ComputerLanguage:Mx4rv36oXZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ComputerLanguage:Mx4rv36oXZwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ComputerLanguage:Mx4rv36oXZwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg - Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 1 | DISJOINT |
| Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA - PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 1 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | PhysicalDevice:Mx4rvVjHL5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Train-TransportationDevice:Mx4rvVjIJZwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | CollegeCoach:Mx4rmy4ToLZbEd2AAAAhm0vLxw | 1 | DISJOINT |
| Color:Mx4rr19QJHStEdaAAACgyZzFrg | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT, JOINT typeGenls |
| Color:Mx4rr19QJHStEdaAAACgyZzFrg | SoccerPlayer:Mx4rvVkDmZwpEbGdrcN5Y29ycA | 1 | DISJOINT, JOINT typeGenls |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Athlete:Mx4rvVi--5wpEbGdrcN5Y29ycA | Color:Mx4rr19QJHStEdaAAACgyZzFrg | 1 | DISJOINT, JOINT typeGenls |
| River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| PoliticalParty:Mx4rvVj82pwpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA - Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 1 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MusicalComposition:Mx4rwUwN3ZwpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 1 | DISJOINT |
| PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| EukaryoticCell:Mx4rvVju55wpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Mammal:Mx4rvVimKJwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Organism-Whole:Mx4rvVjE1pwpEbGdrcN5Y29ycA - Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Organization:Mx4rvVjVT5wpEbGdrcN5Y29ycA | Racehorse:Mx4rdDJ92McaEdmAAAACs6hRjg | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | TransportFacility:Mx4rvWjXAJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | Language:Mx4rvVj0iZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Cleric:Mx4rvVjaa5wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Cleric:Mx4rvVjaa5wpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Cleric:Mx4rvVjaa5wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| Bishop-Clerical:Mx4rwN8hS5wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Bishop-Clerical:Mx4rwN8hS5wpEbGdrcN5Y29ycA | Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| Country:Mx4rvViIeZwpEbGdrcN5Y29ycA | InformationManagementUse:Mx4rG2RbunpTQdefUrwS_Ai9Vg | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | Place:Mx4rvVjTtJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | Village:Mx4rv33BppwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Bishop-Clerical:Mx4rwN8hS5wpEbGdrcN5Y29ycA | PopulatedPlace:Mx4rrPJDpCTfQdeS8IqP1a0lBw | 1 | DISJOINT |
| EducationalOrganization:Mx4rvViNQZwpEbGdrcN5Y29ycA | MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| MusicalPerformer:Mx4rvVjqXpwpEbGdrcN5Y29ycA | University:Mx4rvVjjvpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| BiologicalSpecies:Mx4rvVjK65wpEbGdrcN5Y29ycA | Food:Mx4rvVi9i5wpEbGdrcN5Y29ycA | 1 | DISJOINT, JOINT typeGenls |
| Animal:Mx4rvViwMZwpEbGdrcN5Y29ycA | Food:Mx4rvVi9i5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Automobile:Mx4rvViVwZwpEbGdrcN5Y29ycA | SoccerTeam:Mx4rvViLwpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Automobile:Mx4rvViVwZwpEbGdrcN5Y29ycA | SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| SportsTeam:Mx4rvViwbJwpEbGdrcN5Y29ycA | TransportationDevice-Vehicle:Mx4rwLzhaZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | MediaOrganization:Mx4rv9YQyZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| AilmentCondition:Mx4rwQwYVpwpEbGdrcN5Y29ycA | ConflictEvent:Mx4rvyEmy5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA - VisibleThing:Mx4r4-ShYsdNEdaAAACQJ5paaQ |
| ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA - SpatialThing-Localized:Mx4rwS68M5wpEbGdrcN5Y29ycA |
| Color:Mx4rr19QJHStEdaAAACgyZzFrg | ConceptualWork:Mx4rwClAZJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Brain:Mx4rvVjT65wpEbGdrcN5Y29ycA | RecordCompany:Mx4rwNdapZwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Brain:Mx4rvVjT65wpEbGdrcN5Y29ycA | Business:Mx4rvVjQNpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | NaturalThing:Mx4rvn7CU5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | Stream:Mx4rvVkHdJwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | River:Mx4rvVkHM5wpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Album-IBO:Mx4rwQiJXpwpEbGdrcN5Y29ycA | BodyOfWater:Mx4rvViE_JwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| LegislativeOrganization:Mx4rteh8Dh5sQdeGx9CE3Izj5w | Person:Mx4rvViAkpwpEbGdrcN5Y29ycA | 1 | DISJOINT |
| Artist:Mx4rwMcZI5wpEbGdrcN5Y29ycA | LegislativeOrganization:Mx4rteh8Dh5sQdeGx9CE3Izj5w | 1 | DISJOINT |