## Cross-validation of SD and A. Pohl mappings

[Intersection](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/intersection_categories_to_cyc.csv) (category-wise) of these manual mappings gives 887 entries. 
109 among them were [inconsistent](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/conflicts_category_wise.csv) (conflicting entries are in-lined below). These conflicts were [resolved manually](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/conflicts_resolution.csv). 

A. Pohl mapping [missed 501 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_apohl.csv) from SD. These mappings [were reviewed](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_apohl_reviewed.csv). 

SD mapping [missed 1253 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/missing_in_sd.csv) from A. Pohl mapping. 

All these results were merged into one file yielding [2572 mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/manual_reference_mapping.csv), which are used 
as a reference mapping. They are used to measure the performance of the automatic mapping and
serve as supplementary mapping information.

## Conflicts between SD and A. Pohl mappings category-wise

| Category | apohl_categories_to_cyc.csv | sd_categories_to_cyc.csv |
| --- | --- | --- |
|Songs|Song-CW|Lyric-WordsToSong|
|Schools|School-AcademicOrganization|SchoolInstitution|
|Islands|Island|IslandRegion|
|Elections|Election|GeneralElection|
|Parks|Park|ParkGateway|
|Years|CalendarYear|GregorianYear|
|Landforms|TopographicalFeature|Landscape|
|Publications|PublishedMaterial|PropositionalConceptualWork|
|Operas|MusicalComposition-Opera|Opera-CW|
|Jews|JewishPerson|EthnicGroupOfIsraeliJews|
|Arts|ArtObject|Arts|
|Libraries|Library-Organization|LibrarySpace|
|Borders|Borderline|GeopoliticalBorder|
|Regions|GeographicalRegion|Region|
|Muslims|MuslimPerson|MuslimOrganization|
|Plants|Plant|PlantBLO|
|Philippines|PhilippinesPerson|Philippines|
|Forts|FortTheShelterRegion|Fortification|
|Parishes|LocalReligiousCongregation|Parish-Catholic|
|Telecommunications|TelecommunicationsCompany|TelecommunicationsIndustry|
|Synagogues|Synagogue-Building|Synagogue-LocalCongregation|
|Rights|Entitlement|HumanRight|
|Rules|CodeOfConduct|Protocol|
|Mines|Mine-Weapon|Mine-ExcavationFacility|
|Tornadoes|TornadoAsEvent|TornadoAsObject|
|Tanks|Tank-Vehicle|LiquidStorageTank|
|Drugs|DrugSubstance|GenericDrug|
|Zoos|ZooGrounds|ZooOrganization|
|Criminals|Criminal|Outlaw|
|Frigates|ModernFrigate|Frigate-SailingShip|
|Reservoirs|WaterReservoir|FluidReservoir|
|Symbols|SymbolicThing|GraphicalAIS|
|Occupations|PersonTypeByOccupation|Occupation-AnimalActivity|
|Protests|PublicProtesting|PoliticalProtesting|
|Essays|AcademicEssay|LiteraryWork-CW|
|Resorts|Resort-Attraction|ResortFacility|
|Seasons|CalendarSeasonType|ClimaticSeasons-Time-Topic|
|Admirals|Admiral-Rank|RearAdmiral-Rank|
|Manuscripts|Manuscript-Handwritten|Manuscript-CW|
|Laos|LaotianPerson|Laos|
|Networks|PathArtifactSystem|Network|
|Cameras|Camera|FilmCamera|
|Socialists|[:BelieverFn, :Socialism]|Socialist|
|Theories|TheoreticalConstruct|PhilosophicalTheory|
|Cattle|Cattle|Cattle-Domestic|
|Documents|Document|Document-CW|
|Rocks|StoneStuff|StoneObject-Natural|
|Genres|ObjectTypeByStyle|Geocode|
|Acids|ChemicallyAcidicSubstance|AcidType|
|Plays|PlayScript|Play-CW|
|Waves|WavePropagation|Wave-Liquid|
|Grasses|Grass-Plant|GrassFamily|
|Helicopters|Helicopter|TransportHelicopter|
|Cosmetics|Makeup|CosmeticsMarketCategory|
|Producers|ManufacturingOrganization|Producer|
|Armies|Army-MilitaryEchelon|MilitaryOrganization|
|Algae|Algae|AlgaeSubkingdom|
|Mysteries|PropositionalConceptualWork-MysteryGenre|MysteryStory-Generic|
|Metals|Metal|AlkalineEarthMetalElementType|
|Symptoms|AilmentSymptom|AilmentCondition|
|Pharmacies|PharmaceuticalDispensingOrganization|Pharmacy|
|Trials|Trial|Trial-Criminal|
|Scales|Scale-Specification|Scale-MeasuringDevice|
|Bakeries|BakeryStore|Bakery|
|Fireworks|Firework-PyrotechnicDevice|Firework-Display|
|Continents|Continent|Continent-Generic|
|Explosives|ExplosiveDevice|Highway|
|Vegetables|Vegetable-Plant|Vegetable-Food|
|Organs|Organ|InternalOrgan|
|Filters|PhysicalFilter|Filter|
|Solids|Solid-StateOfMatter|SolidTangibleArtifact|
|Puzzles|Puzzle-Generic|Puzzle|
|Sanctuaries|ShelterConstruction|Haven|
|Buses|Bus-RoadVehicle|Butcher|
|Diets|WeightLossProgram|DietProgram|
|Pyramids|PyramidMonument|Pyramid|
|Pumps|Pump-Generic|Pump-Mechanical|
|Semiconductors|SemiconductorDevice|SemiconductorStuff|
|Sensors|Sensor|Sensor-Device|
|Marches|Marching|ProtestMarch|
|Cables|Cable|Cockatoo|
|Doors|Doorway|DoorInABuilding|
|Valves|Valve|Valve-Unidirectional|
|Biomes|Biome|BiomeType|
|Pens|WritingPen|Pen-TheProgram|
|Epidemics|Epidemic|InfectiousDiseaseEpidemic|
|Injuries|Injury-Object|Ink|
|Options|FinancialOption|OptionToSell|
|Ideologies|BeliefSystem|PoliticalBeliefSystem|
|Crystals|Crystalline|IonicCompound|
|Clubs|Club-Organization|SocialClub-Organization|
|Debates|Debate|PoliticalDebate|
|Bloods|Blood|CriminalOrganization|
|Yeasts|Yeast|HemiascomyceteClass|
|Detectors|Sensor|Sensor-Device|
|Sales|OfferingForSale|SalesActivity|
|Legumes|Legume-ThePlant|LegumeOrder|
|Paramedics|EmergencyMedicalTechnician|EmergencyWorker|
|Orchids|OrchidOrder|Orchid|
|Bovines|Cattle-Domestic|Cow|
|Dice|Die-TheCube|DiceGame|
|Clouds|CloudlikeObject|Clown|
|Seats|SeatingDevice|SeatingDeviceSeat|
|Genes|GeneTypeBySpeciesAndProductFamily|Gene-HereditaryUnit|
|Fuels|Fuel|CombustibleFuelSubstance|
|Zones|Zone-State-Geopolitical|Zone|
|Hypotheses|Hypothesis|AbductiveInferenceProcess|
|Lathes|Lathe|MachineTool|
|Sects|BeliefSystemFocusGroup|ReligiousDenomination|

