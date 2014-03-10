# Automatic mapping based on Umbel name and label

`category-mapping$ ruby utils/compare_with_cyc.rb -f names.csv -m mapping.csv -e missing.csv -a ambiguous.csv`

Mapped: 25875

Ambiguous: 123

Missing: 293

***

Cyc mapping to Umbel: 18470 - http://www.cyc.com/sites/default/files/downloads/opencyc-latest.owl.gz

Cyc mapping to Umbel 2008: 18455 - http://www.cyc.com/sites/default/files/downloads/opencyc-2008-06-10.owl.gz

Added Umbel concepts in v. 1.04: 80 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/added_to_umbel.txt

# Approach

1. Apply Cyc mapping
2. Apply Cyc mapping 2008
  * if Cyc id is not valid currently then it means that concept was deleted
3. Automatic mapping
4. Check Cyc 2008 ontology for the same name concepts
5. Check if Umbel name was added in v. 1.04

Mapped: 26072 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_cyc_mapping.csv

Ambiguous: 24 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/ambiguous_umbel_mappings.csv

Missing: 195 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/not_present_in_cyc.csv

# Stats

## Deleted Cyc ids after 2008: 28

| Umbel | Deleted Cyc id |
| --- | --- |
| AlphaAdrenergicBlockingAgent | Mx4rwP3-WJwpEbGdrcN5Y29ycA |
| AntiRetroviralDrugClass | Mx4rZjyCWN1AQdaJ34NiLn4vKA |
| AntibodyType | Mx4rv3cDeZwpEbGdrcN5Y29ycA |
| BakingSoda | Mx4rvVkB2ZwpEbGdrcN5Y29ycA |
| BinaryExecutableFile | Mx4rjzF5bhdUEdaAAACgye_mtA |
| BiologicalCatabolismEvent | Mx4rvVjvR5wpEbGdrcN5Y29ycA |
| BiologicalMetabolismEvent | Mx4rvVjuSJwpEbGdrcN5Y29ycA |
| CellPartEnzymatic | Mx4rTJU_pHS7EdaAAACgyZzFrg |
| CircuitWire | Mx4rvVjkrJwpEbGdrcN5Y29ycA |
| Collection_Group | Mx4rfCIkVsb5EdmAAAACs6hRjg |
| Concentration_PartsPerVolume | Mx4rvVjkRJwpEbGdrcN5Y29ycA |
| DaffodilPlant | Mx4rYUZbuia6QdiKyLfa4ZvHig |
| Diode_Microelectronic | Mx4rAgcCjhyiQdiNLMWgriOgkA |
| DrugProduct | Mx4rvViu95wpEbGdrcN5Y29ycA |
| Enzymatic | Mx4rYSqpvnS_EdaAAACgyZzFrg |
| EukaryoticDNAMolecule | Mx4rwPM2eZwpEbGdrcN5Y29ycA |
| Fool | Mx4rP9kKNSwaEdiUggAH6RYvSQ |
| HydrocyanicAcid | Mx4rk4YlSvjcQdaTcrW4KkVszg |
| I2Molecule | Mx4ruEcJxGiCQdeJO_1wmx-HOQ |
| Messaging | Mx4rZI4GxieKQdiXm9iuhTtzEA |
| MitoticCellDivision | Mx4rv_-6FJwpEbGdrcN5Y29ycA |
| MolecularChlorine | Mx4rx7lVqDe7QdeKFu5CgJy0xQ |
| Myxomycota | Mx4rvdz_GJwpEbGdrcN5Y29ycA |
| PhosphateRadical | Mx4rwJqpZJwpEbGdrcN5Y29ycA |
| PhosphorousTrichloride | Mx4rH1fiAL7XQdeC6v6OGy1Xkw |
| ProtectiveCovering | Mx4rvVkJRJwpEbGdrcN5Y29ycA |
| StomachSecretionInhibitor | Mx4rvhWpQ5wpEbGdrcN5Y29ycA |
| WoodCraft | Mx4rwIH3I5wpEbGdrcN5Y29ycA |

## Different automatic mapping to Cyc mapping: 10

Many differences refers to concepts connected with `rewriteOf` relation (directed version of `equals`).

| Umbel | Cyc mapping | Automatic mapping |
| --- | --- | --- |
| CellularRespiration | CellularRespiration-Aerobic | CellularRespiration |
| ComputerMemory | ComputerHardwareMemoryStorageUnit | ComputerMemory-Abstract |
| EthylAlcohol | Ethanol | Alcohol-Compound |
| Gamete | Gamete-Mature | Gamete |
| Horseback_riding | [:TransportViaFn, :"Horse-Domesticated"] | HorsebackRiding |
| Illumination | [:WaveEmissionFn, :VisibleLight] | illuminationLevel |
| Membrane_Biological | BiologicalMembrane | Membrane |
| Mushroom | Mushroom-Broadly | [:StuffFn, :"Mushroom-Broadly"] |
| TCP_packet | [:TransportLayerProtocolFn, :TransmissionControlProtocol] | Packet-TCP |
| Tea | [:StuffFn, [:LeafFn, :TeaPlant]] | Tea-Beverage |

## Cyc concepts (from 2008 too) with the same name as Umbel concept, but with different mapping

| Umbel | Proposed mapping | Cyc same name concept id | Cyc name currently |
| --- | --- | --- | --- |
| AntiRetroviralDrugClass | Mx4rc184Z2TXEd6BxwAhm0kILA (AntiRetroviralDrug) | Mx4rZjyCWN1AQdaJ34NiLn4vKA |  (deleted) |
| Benadryl | Mx4rlEVnPTKyTM6RlY1fJI6Fbw (Benadryl) | Mx4rwP1Yo5wpEbGdrcN5Y29ycA |  Diphenhydramine |
| BinaryExecutableFile | Mx4rUfPbIpcGRdqZOcLlH6jmAg (ExecutableComputerFile-AIS) | Mx4rjzF5bhdUEdaAAACgye_mtA |  (deleted) |
| BiologicalMetabolismEvent | Mx4rnfnIcKR3SRaFdQah7AJPWg (Metabolism) | Mx4rvVjuSJwpEbGdrcN5Y29ycA |  (deleted) |
| CardiacCatheterization | Mx4rRtni6IBBEd2AAABQjYGu0g (CardiacCatheterization) | Mx4rSQRLnq2TEduAAAAOpmP6tw |  CardiacCatheterization-Diagnostic |
| CathodeRayTube | Mx4rXCI_bKU4Ed2AAABQjYGu0g (CathodeRayTube) | Mx4rwPvIT5wpEbGdrcN5Y29ycA |  CRTDisplay |
| CellularRespiration | Mx4rvVjMk5wpEbGdrcN5Y29ycA (CellularRespiration-Aerobic) | Mx4rnzjVgRIZSY-6zk_1S8lNgg | CellularRespiration |
| Chromosome | Mx4roUMPbNyXT4KA9DIgMUeNXg (Chromosome) | Mx4rv5eB6ZwpEbGdrcN5Y29ycA |  EukaryoticChromosome |
| ChromosomeMovesToPole | Mx4rVu-I5ocVSFSTN1u1InzFHg (ChromosomeMovesToPole) | Mx4rwIUHdZwpEbGdrcN5Y29ycA |  SisterChromosomeMovesToPole-Mitosis |
| CircuitWire | Mx4r1cMeHszYTFyao37HLiw83Q (Wire-IntegratedCircuit) | Mx4rvVjkrJwpEbGdrcN5Y29ycA |  (deleted) |
| DaffodilPlant | Mx4rvVigAJwpEbGdrcN5Y29ycA (Narcissus) | Mx4rYUZbuia6QdiKyLfa4ZvHig |  (deleted) |
| E_book | Mx8Ngh4rvXNIP5wpEbGdrcN5Y29ycB4rvVjmq5wpEbGdrcN5Y29ycA ([:ElectronicFn, :"Book-CW"]) | Mx4rdXhRBCtEQdiJYc-Patpo1g |  (deleted) |
| Fool | Mx4rveCe75wpEbGdrcN5Y29ycA (Deceiving) | Mx4rP9kKNSwaEdiUggAH6RYvSQ |  (deleted) |
| Gamete | Mx4rvfk5a5wpEbGdrcN5Y29ycA (Gamete-Mature) | Mx4ro7hLXTSVSyW4BSw1T7EntQ | Gamete |
| HIV | Mx4r1k0GqhWNQmGLaB2pFTCXjA (HIV) | Mx4rwPvQnZwpEbGdrcN5Y29ycA |  HumanImmunodeficiencyVirus |
| HydrocyanicAcid | Mx4rwHZmwJwpEbGdrcN5Y29ycA (HydrogenCyanide) | Mx4rk4YlSvjcQdaTcrW4KkVszg |  (deleted) |
| I2Molecule | Mx4rAT0DpCQxQdefwtZXulJUTQ (IodineMolecule) | Mx4ruEcJxGiCQdeJO_1wmx-HOQ |  (deleted) |
| MolecularChlorine | Mx8Ngh4rwBhyv5wpEbGdrcN5Y29ycB4ruc1wvmhdQdeVSb9Q-iwELw ([:ChemicalSubstanceFn, :Cl2Molecule]) | Mx4rx7lVqDe7QdeKFu5CgJy0xQ |  (deleted) |
| Myxomycota | Mx4rvVj3xJwpEbGdrcN5Y29ycA (SlimeMold) | Mx4rvdz_GJwpEbGdrcN5Y29ycA |  (deleted) |
| PhosphateRadical | Mx4rJ5H01RvZTUWNSvV-Y9_OOw (MonophosphateGroup) | Mx4rwJqpZJwpEbGdrcN5Y29ycA |  (deleted) |
| PhosphorousTrichloride | Mx4rveEkqmoIQdeV_ID9GGYhFw (PhosphorusTrichloride) | Mx4rH1fiAL7XQdeC6v6OGy1Xkw |  (deleted) |
| ProtectiveCovering | Mx4rv9GQZJwpEbGdrcN5Y29ycA (Cover-Protector) | Mx4rvVkJRJwpEbGdrcN5Y29ycA |  (deleted) |
| WoodCraft | Mx4rvp6_g5wpEbGdrcN5Y29ycA (Woodworking) | Mx4rwIH3I5wpEbGdrcN5Y29ycA |  (deleted) |

## Among missing - Cyc concepts (from 2008 too) with the same name as Umbel concept

| Umbel | Cyc same name concept | Cyc name currently |
| --- | --- | --- |
| AlphaAdrenergicBlockingAgent | Mx4rwP3-WJwpEbGdrcN5Y29ycA |  (deleted) |
| AntibodyType | Mx4rv3cDeZwpEbGdrcN5Y29ycA |  (deleted) |
| BakingSoda | Mx4rvVkB2ZwpEbGdrcN5Y29ycA |  (deleted) |
| BiologicalCatabolismEvent | Mx4rvVjvR5wpEbGdrcN5Y29ycA |  (deleted) |
| BiologicalProcessType | Mx4ruq36tDL2EdaAAABQ2sS97g |  (deleted) |
| CellPartEnzymatic | Mx4rTJU_pHS7EdaAAACgyZzFrg |  (deleted) |
| Collection_Group | Mx4rfCIkVsb5EdmAAAACs6hRjg |  (deleted) |
| Concentration_PartsPerVolume | Mx4rvVjkRJwpEbGdrcN5Y29ycA |  (deleted) |
| Condensing | Mx4rvgEWPZwpEbGdrcN5Y29ycA |  Condensation |
| Diode_Microelectronic | Mx4rAgcCjhyiQdiNLMWgriOgkA |  (deleted) |
| DrugProduct | Mx4rvViu95wpEbGdrcN5Y29ycA |  (deleted) |
| Enzymatic | Mx4rYSqpvnS_EdaAAACgyZzFrg |  (deleted) |
| EukaryoticDNAMolecule | Mx4rwPM2eZwpEbGdrcN5Y29ycA |  (deleted) |
| Messaging | Mx4rZI4GxieKQdiXm9iuhTtzEA |  (deleted) |
| MitoticCellDivision | Mx4rv_-6FJwpEbGdrcN5Y29ycA |  (deleted) |
| Population | Mx4rveBGwJwpEbGdrcN5Y29ycA |  Population-Ecological |
| StomachSecretionInhibitor | Mx4rvhWpQ5wpEbGdrcN5Y29ycA |  (deleted) |

## Among ambiguous - Cyc concepts (from 2008 too) with the same name as Umbel concept

| Umbel | Cyc same name concept | Cyc name currently |
| --- | --- | --- |
| AcrylicResin | Mx4rgA7sdHXLQdeA04J4f56iqg | AcrylicPlastic |
| Colliding | Mx4rvVj-kJwpEbGdrcN5Y29ycA | Collision |
| Couple_PairOfPeople | Mx4rvgEOXJwpEbGdrcN5Y29ycA | Couple-Heterosexual |
| Playing | Mx4rwJRiEpwpEbGdrcN5Y29ycA | Playing-Primate |
| Proteus_Genus | Mx4rvYScMpwpEbGdrcN5Y29ycA | Proteus-BacteriumGenus |
| Providencia_Genus | Mx4rvqSIo5wpEbGdrcN5Y29ycA | Providencia |

## Mappings to the same Cyc id

| Umbel 1 | Umbel 2 | Cyc id | Cyc name |
| --- | --- | --- | --- |
| DrainageBasin | DrainageArea | Mx4rREpLmCTbQdeEPsR4RLgaCQ | DrainageBasin |
| ExchangeOfUserRights | Exchange | Mx4rvViQlpwpEbGdrcN5Y29ycA | ExchangeOfUserRights |
| Facilty_Agricultural | AgriculturalFacility | Mx4rvtKtkZwpEbGdrcN5Y29ycA | AgriculturalFacility |
| Fool | Deceiving | Mx4rveCe75wpEbGdrcN5Y29ycA | Deceiving |
| Hallway | AccessCorridor | Mx4rvVieuJwpEbGdrcN5Y29ycA | Hallway |
| Housepainter | HousePainter | Mx4rwQB78ZwpEbGdrcN5Y29ycA | Housepainter |
| HydrogenCyanide | HydrocyanicAcid | Mx4rwHZmwJwpEbGdrcN5Y29ycA | HydrogenCyanide |
| MolecularIodine | I2Molecule | Mx4rAT0DpCQxQdefwtZXulJUTQ | IodineMolecule |
| Narcissus | DaffodilPlant | Mx4rvVigAJwpEbGdrcN5Y29ycA | Narcissus |
| ProtectiveCovering | Cover_Protector | Mx4rv9GQZJwpEbGdrcN5Y29ycA | Cover-Protector |
| SlimeMold | Myxomycota | Mx4rvVj3xJwpEbGdrcN5Y29ycA | SlimeMold |
| TireShop | AutoTireStore | Mx4rvVi_vZwpEbGdrcN5Y29ycA | AutoTireStore |
| Woodworking | WoodCraft | Mx4rvp6_g5wpEbGdrcN5Y29ycA | Woodworking |
| Address_LocationDesignator | Address_PhysicalLocationDesignator | Mx4rvVkKGJwpEbGdrcN5Y29ycA | Address-PhysicalLocationDesignator |
| AerobicPhysiology | AerobicBLO | Mx4r_YaGynS6EdaAAACgyZzFrg | AerobicBLO |
| Airliner | CommercialAirliner | Mx4r0Z1FHjDhQdiBpokGyffSPA | CommercialAirliner |
| AnaerobicPhysiology | AnaerobicBLO | Mx4rLD9NmnS6EdaAAACgyZzFrg | AnaerobicBLO |
| Antihypertensive_Drug | AntihypertensiveDrugSubstance | Mx4rwP1XR5wpEbGdrcN5Y29ycA | AntihypertensiveDrugSubstance |
| Archaebacteria_Division | Archaea | Mx4rwBefgpwpEbGdrcN5Y29ycA | Archaea |
| Bankruptcy | BankruptcyProceeding | Mx4rwUKUSZwpEbGdrcN5Y29ycA | BankruptcyProceeding |
| Biopolymer | BiopolymerMolecule | Mx4rvmpwB5wpEbGdrcN5Y29ycA | BiopolymerMolecule |
| Bird_digestive_tract | Fowl_digestive_tract | Mx8Ngx4rwKSh9pwpEbGdrcN5Y29ycB4rvVi8SJwpEbGdrcN5Y29ycB4rvVi0GpwpEbGdrcN5Y29ycA | [:OrganismPartTypeFn, :Bird, :DigestiveSystem] |
| Bomb_Homemade | HomemadeBomb | Mx4r-qe5pvUGQdeQL8Qs94Nclw | HomemadeBomb |
| ConsumerElectronics | ConsumerElectronicDevice | Mx4r4rDPYCs8EdiUgAAH6RYvSQ | ConsumerElectronicDevice |
| DengueFever_Virus | DengueFeverVirus | Mx4rv5ysipwpEbGdrcN5Y29ycA | DengueFeverVirus |
| Diploid | DiploidOrganism | Mx4rOFgaZnTAEdaAAACgyZzFrg | DiploidOrganism |
| Electrocution | Electrocution_Execution | Mx4roaoaGrjDEdmAAAACs6hRjg | Electrocution-Execution |
| Enzyme | EnzymeMolecule | Mx4rvfBoWZwpEbGdrcN5Y29ycA | EnzymeMolecule |
| Exercising_equipment | Exercise_equipment | Mx8Ngh4rvczo65wpEbGdrcN5Y29ycB4rvVisApwpEbGdrcN5Y29ycA | [:EquipmentTypeForEventTypeFn, :Exercising] |
| Fermented | FermentedStuff | Mx4r3vCONnS6EdaAAACgyZzFrg | FermentedStuff |
| FoodDrinkAndIngredients | FoodOrDrinkOrIngredient | Mx4rKsqUwjRYEdqAAAACs2IMmw | FoodOrDrinkOrIngredient |
| Game_of_hockey | Hockey_game | Mx8Ngh4rvoxIHZwpEbGdrcN5Y29ycB4rvVjv9ZwpEbGdrcN5Y29ycA | [:GameFn, :Hockey] |
| Game_of_soccer | Soccer_game | Mx8Ngh4rvoxIHZwpEbGdrcN5Y29ycB4rvVjxhJwpEbGdrcN5Y29ycA | [:GameFn, :Soccer] |
| HIVPositive | HIVInfection | Mx4rwP1W6pwpEbGdrcN5Y29ycA | HIVInfection |
| HantaVirus | Hantavirus | Mx4rvG5Psq2UEdeWogACs6hPlA | Hantavirus |
| Haploid | HaploidOrganism | Mx4rvd7-xnS_EdaAAACgyZzFrg | HaploidOrganism |
| Hexaploid | HexaploidOrganism | Mx4rSjK82HS6EdaAAACgyZzFrg | HexaploidOrganism |
| HistoricHuman | HistoricFigure | Mx4rwKQB3pwpEbGdrcN5Y29ycA | HistoricFigure |
| JapaneseEncephalitis_Virus | JapaneseEncephalitisVirus | Mx4rvi2ld5wpEbGdrcN5Y29ycA | JapaneseEncephalitisVirus |
| Kareteka | Karateka | Mx4rt9jf9hIXQdeW3dNaa6cGtA | Karateka |
| LawSuit | Lawsuit | Mx4rvVj8upwpEbGdrcN5Y29ycA | Lawsuit |
| LightBulbIncandescent | LightBulb_Incandescent | Mx4rvVjBp5wpEbGdrcN5Y29ycA | LightBulb-Incandescent |
| Louping_Ill_Virus | LoupingIllVirus | Mx4rvWydwZwpEbGdrcN5Y29ycA | LoupingIllVirus |
| LymphocyticChoriomeningitis_Virus | LymphocyticChoriomeningitisVirus | Mx4rv_dJG5wpEbGdrcN5Y29ycA | LymphocyticChoriomeningitisVirus |
| Manufacturer_of_electronics | Electronic_device_manufacturer | Mx8Ngh4rvkpzWpwpEbGdrcN5Y29ycB4rvViQlZwpEbGdrcN5Y29ycA | [:ManufacturerFn, :ElectronicDevice] |
| Marburg_Virus | MarburgVirus | Mx4rwS0NhpwpEbGdrcN5Y29ycA | MarburgVirus |
| Measles_Virus | MeaslesVirus | Mx4rt2u-8rYREdeT8QACs6hPlA | MeaslesVirus |
| MediterraneanSpottedFever_Bacterium | RickettsiaConorii | Mx4rwIE5IpwpEbGdrcN5Y29ycA | RickettsiaConorii |
| MetaTarsal | Metatarsal | Mx4rwOQVFZwpEbGdrcN5Y29ycA | Metatarsal |
| Misses__jeans | Jeans_used_by_female_teenagers | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rvgHis5wpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA | [:ArtifactTypeForUserTypeFn, :Jeans, [:FemaleFn, :HumanTeenager]] |
| Misses__long_pants | Long_pants_used_by_female_teenagers | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rvVjdBJwpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA | [:ArtifactTypeForUserTypeFn, :LongPants, [:FemaleFn, :HumanTeenager]] |
| Misses__pants | Pair_of_pants_used_by_female_teenagers | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rwPvIyJwpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA | [:ArtifactTypeForUserTypeFn, :Pants, [:FemaleFn, :HumanTeenager]] |
| MonkeyPox | Monkeypox | Mx4rwKClDpwpEbGdrcN5Y29ycA | Monkeypox |
| MonkeyPox_Virus | MonkeypoxVirus | Mx4rv9SKGJwpEbGdrcN5Y29ycA | MonkeypoxVirus |
| Mumps_Virus | MumpsVirus | Mx4rt2vmALYREdeT8QACs6hPlA | MumpsVirus |
| NCAABasketballTournament_Men | NCAAMensDivision1BasketballChampionshipTournament | Mx4rvr2NKpwpEbGdrcN5Y29ycA | NCAAMensDivision1BasketballChampionshipTournament |
| NasoPharynx | Nasopharynx | Mx4rwUPoDJwpEbGdrcN5Y29ycA | Nasopharynx |
| Oropouche_Virus | OropoucheVirus | Mx4rvkLJ45wpEbGdrcN5Y29ycA | OropoucheVirus |
| OxyphobicPhysiology | OxyphobicBLO | Mx4rN6ew7HS-EdaAAACgyZzFrg | OxyphobicBLO |
| Polyploid | PolyploidOrganism | Mx4rxA1EDHS-EdaAAACgyZzFrg | PolyploidOrganism |
| ProteaseInhibitorDrugClass | ProteaseInhibitor | Mx4rUKRDPN1OQdacecIas_fL_Q | ProteaseInhibitor |
| Rabies_Virus | RabiesVirus | Mx4rvifi15wpEbGdrcN5Y29ycA | RabiesVirus |
| RiftValleyFever_Virus | RiftValleyFeverVirus | Mx4rvbP5JZwpEbGdrcN5Y29ycA | RiftValleyFeverVirus |
| Sequel | Sequel_CW | Mx4rj5pyBSzGEdiUgwAH6RYvSQ | Sequel-CW |
| Solid_plastics | Solid_plastic | Mx8Ngh4rwPzX0JwpEbGdrcN5Y29ycB4rvVj0lpwpEbGdrcN5Y29ycA | [:SolidFn, :Plastic] |
| Tetraploid | TetraploidOrganism | Mx4r-i9trnS9EdaAAACgyZzFrg | TetraploidOrganism |
| TouchSensitiveScreen | Touchscreen | Mx4rvVionJwpEbGdrcN5Y29ycA | Touchscreen |
| Triploid | TriploidOrganism | Mx4rzYVdynS6EdaAAACgyZzFrg | TriploidOrganism |
| YellowFever_Virus | YellowFeverVirus | Mx4rwQfSV5wpEbGdrcN5Y29ycA | YellowFeverVirus |

# Proposed works

Check parents after mapping. It will increase number of ambiguous mappings.