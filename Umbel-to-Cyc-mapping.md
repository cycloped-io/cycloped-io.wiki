We use Cyc knowledge and engine in algorithms, so we need a mapping between Cyc and Umbel, to convert
the results into Umbel terminology.

## Automatic mapping based on Umbel concept names and labels

Umbel ontology is based on Cyc. Most of the concept names are the same, so string matching is usually enough. Another resource used are labels of Umbel concept. 

We use [OpenCyc v.4](http://sw.opencyc.org/downloads/opencyc_owl_downloads_v4/opencyc-latest.owl.gz) and 
[Umbel v.1.05](https://github.com/structureddynamics/UMBEL/releases/tag/version-1.05).

The following script produces the automatic mapping:

`category-mapping$ ruby utils/cyc_umbel/compare_with_cyc.rb -f names.csv -m mapping.csv -e missing.csv -a ambiguous.csv`

|Concepts|Count|
|--------|----:|
| Mapped | 25875 |
| Missing| 293 |
| Ambiguous| 123 |

## Improve results and identify problems

We use other resources to improve results. The first one is OpenCyc version from 2008. It can be used to determine Umbel concepts, that were removed or whose names were changed. The other resource is a list of Umbel concepts added in Umbel version 1.04, that Cyc may lacks.

1. Apply Cyc mapping
2. Apply Cyc mapping 2008
  * if Cyc id is not valid currently then it means that concept was deleted
3. Automatic mapping
4. Check Cyc 2008 ontology for the same name concepts
5. Check if Umbel name was added in v. 1.04

`category-mapping$ ruby utils/cyc_umbel/analyse_automatic_mapping.rb`

Also potential problems are identified and showed below.

### Used resources

Cyc mapping to Umbel: 18470 - http://www.cyc.com/sites/default/files/downloads/opencyc-latest.owl.gz

Cyc mapping to Umbel 2008: 18455 - http://www.cyc.com/sites/default/files/downloads/opencyc-2008-06-10.owl.gz

Added Umbel concepts in v. 1.04: 80 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/added_to_umbel.txt

## Results

Mapped: 26072 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping.csv

Ambiguous: 24 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_ambiguous.csv

Missing: 195 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_missing.csv

### Cyc to Umbel

If one Cyc ID have more than one Umbel concept, then we choose:
* not underscored
* Umbel concept, that is the same as Cyc term name

Cyc to Umbel: 25992 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/cyc_to_umbel_mapping.csv

## Identified potential problems

### Deleted Cyc ids after 2008: 28

Table shows Umbel concepts with mapping to Cyc ids in file `opencyc-2008-06-10.owl`, that are invalid (deleted) in OpenCyc 4.0.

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

### Different automatic mapping to Cyc mapping: 10

Table shows Umbel concepts with assigned Cyc terms by automatic mapping, that differ to mapping from OpenCyc. Cyc mapping is applied in result file.

Some differences can refer to concepts connected with `rewriteOf` relation (directed version of `equals`).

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

Mike made a decision to accept automatic mapping versions, except Mushroom and Tea (parent is BiologicalLivingObject). 

### Cyc concepts (from 2008 too) with the same name as Umbel concept, but with different mapping

I tried to find Cyc concepts with the same name as Umbel concepts in `opencyc-2008-06-10.owl`, that its Cyc ids are different to our mapping.

Table shows Umbel concepts with our mapping and mapping found in `opencyc-2008-06-10.owl` (_Cyc same name concept id_). Column `Cyc name currently` refers to Cyc term name in OpenCyc 4.0 - if is different to `Umbel` name, then it means that Cycorp changed it.

| Umbel | Our mapping | Cyc same name concept id | Cyc name currently |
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

### Cyc concepts (from 2008 too) with the same name as Umbel concept

It is the same analysis as above, but among our ambiguous and missing mappings.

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
| AcrylicResin | Mx4rgA7sdHXLQdeA04J4f56iqg | AcrylicPlastic |
| Colliding | Mx4rvVj-kJwpEbGdrcN5Y29ycA | Collision |
| Couple_PairOfPeople | Mx4rvgEOXJwpEbGdrcN5Y29ycA | Couple-Heterosexual |
| Playing | Mx4rwJRiEpwpEbGdrcN5Y29ycA | Playing-Primate |
| Proteus_Genus | Mx4rvYScMpwpEbGdrcN5Y29ycA | Proteus-BacteriumGenus |
| Providencia_Genus | Mx4rvqSIo5wpEbGdrcN5Y29ycA | Providencia |

### Mappings to the same Cyc id

Tables shows pairs of Umbel concepts that have mapping to the same Cyc term. 

| Umbel 1 | Umbel 2 | Cyc name | Cyc id |
| --- | --- | --- | --- |
| DrainageBasin | DrainageArea | DrainageBasin | Mx4rREpLmCTbQdeEPsR4RLgaCQ |
| ExchangeOfUserRights | Exchange | ExchangeOfUserRights | Mx4rvViQlpwpEbGdrcN5Y29ycA |
| Facilty_Agricultural | AgriculturalFacility | AgriculturalFacility | Mx4rvtKtkZwpEbGdrcN5Y29ycA |
| Fool | Deceiving | Deceiving | Mx4rveCe75wpEbGdrcN5Y29ycA |
| Hallway | AccessCorridor | Hallway | Mx4rvVieuJwpEbGdrcN5Y29ycA |
| **Housepainter** | **HousePainter** | Housepainter | Mx4rwQB78ZwpEbGdrcN5Y29ycA |
| HydrogenCyanide | HydrocyanicAcid | HydrogenCyanide | Mx4rwHZmwJwpEbGdrcN5Y29ycA |
| MolecularIodine | I2Molecule | IodineMolecule | Mx4rAT0DpCQxQdefwtZXulJUTQ |
| Narcissus | DaffodilPlant | Narcissus | Mx4rvVigAJwpEbGdrcN5Y29ycA |
| ProtectiveCovering | Cover_Protector | Cover-Protector | Mx4rv9GQZJwpEbGdrcN5Y29ycA |
| SlimeMold | Myxomycota | SlimeMold | Mx4rvVj3xJwpEbGdrcN5Y29ycA |
| TireShop | AutoTireStore | AutoTireStore | Mx4rvVi_vZwpEbGdrcN5Y29ycA |
| Woodworking | WoodCraft | Woodworking | Mx4rvp6_g5wpEbGdrcN5Y29ycA |
| Address_LocationDesignator | Address_PhysicalLocationDesignator | Address-PhysicalLocationDesignator | Mx4rvVkKGJwpEbGdrcN5Y29ycA |
| AerobicPhysiology | AerobicBLO | AerobicBLO | Mx4r_YaGynS6EdaAAACgyZzFrg |
| Airliner | CommercialAirliner | CommercialAirliner | Mx4r0Z1FHjDhQdiBpokGyffSPA |
| AnaerobicPhysiology | AnaerobicBLO | AnaerobicBLO | Mx4rLD9NmnS6EdaAAACgyZzFrg |
| Antihypertensive_Drug | AntihypertensiveDrugSubstance | AntihypertensiveDrugSubstance | Mx4rwP1XR5wpEbGdrcN5Y29ycA |
| Archaebacteria_Division | Archaea | Archaea | Mx4rwBefgpwpEbGdrcN5Y29ycA |
| Bankruptcy | BankruptcyProceeding | BankruptcyProceeding | Mx4rwUKUSZwpEbGdrcN5Y29ycA |
| Biopolymer | BiopolymerMolecule | BiopolymerMolecule | Mx4rvmpwB5wpEbGdrcN5Y29ycA |
| Bird_digestive_tract | Fowl_digestive_tract | [:OrganismPartTypeFn, :Bird, :DigestiveSystem] | Mx8Ngx4rwKSh9pwpEbGdrcN5Y29ycB4rvVi8SJwpEbGdrcN5Y29ycB4rvVi0GpwpEbGdrcN5Y29ycA |
| Bomb_Homemade | HomemadeBomb | HomemadeBomb | Mx4r-qe5pvUGQdeQL8Qs94Nclw |
| ConsumerElectronics | ConsumerElectronicDevice | ConsumerElectronicDevice | Mx4r4rDPYCs8EdiUgAAH6RYvSQ |
| **DengueFever_Virus** | **DengueFeverVirus** | DengueFeverVirus | Mx4rv5ysipwpEbGdrcN5Y29ycA |
| Diploid | DiploidOrganism | DiploidOrganism | Mx4rOFgaZnTAEdaAAACgyZzFrg |
| Electrocution | Electrocution_Execution | Electrocution-Execution | Mx4roaoaGrjDEdmAAAACs6hRjg |
| Enzyme | EnzymeMolecule | EnzymeMolecule | Mx4rvfBoWZwpEbGdrcN5Y29ycA |
| Exercising_equipment | Exercise_equipment | [:EquipmentTypeForEventTypeFn, :Exercising] | Mx8Ngh4rvczo65wpEbGdrcN5Y29ycB4rvVisApwpEbGdrcN5Y29ycA |
| Fermented | FermentedStuff | FermentedStuff | Mx4r3vCONnS6EdaAAACgyZzFrg |
| FoodDrinkAndIngredients | FoodOrDrinkOrIngredient | FoodOrDrinkOrIngredient | Mx4rKsqUwjRYEdqAAAACs2IMmw |
| Game_of_hockey | Hockey_game | [:GameFn, :Hockey] | Mx8Ngh4rvoxIHZwpEbGdrcN5Y29ycB4rvVjv9ZwpEbGdrcN5Y29ycA |
| Game_of_soccer | Soccer_game | [:GameFn, :Soccer] | Mx8Ngh4rvoxIHZwpEbGdrcN5Y29ycB4rvVjxhJwpEbGdrcN5Y29ycA |
| HIVPositive | HIVInfection | HIVInfection | Mx4rwP1W6pwpEbGdrcN5Y29ycA |
| **HantaVirus** | **Hantavirus** | Hantavirus | Mx4rvG5Psq2UEdeWogACs6hPlA |
| Haploid | HaploidOrganism | HaploidOrganism | Mx4rvd7-xnS_EdaAAACgyZzFrg |
| Hexaploid | HexaploidOrganism | HexaploidOrganism | Mx4rSjK82HS6EdaAAACgyZzFrg |
| HistoricHuman | HistoricFigure | HistoricFigure | Mx4rwKQB3pwpEbGdrcN5Y29ycA |
| **JapaneseEncephalitis_Virus** | **JapaneseEncephalitisVirus** | JapaneseEncephalitisVirus | Mx4rvi2ld5wpEbGdrcN5Y29ycA |
| Kareteka | Karateka | Karateka | Mx4rt9jf9hIXQdeW3dNaa6cGtA |
| **LawSuit** | **Lawsuit** | Lawsuit | Mx4rvVj8upwpEbGdrcN5Y29ycA |
| **LightBulbIncandescent** | **LightBulb_Incandescent** | LightBulb-Incandescent | Mx4rvVjBp5wpEbGdrcN5Y29ycA |
| **Louping_Ill_Virus** | **LoupingIllVirus** | LoupingIllVirus | Mx4rvWydwZwpEbGdrcN5Y29ycA |
| **LymphocyticChoriomeningitis_Virus** | **LymphocyticChoriomeningitisVirus** | LymphocyticChoriomeningitisVirus | Mx4rv_dJG5wpEbGdrcN5Y29ycA |
| Manufacturer_of_electronics | Electronic_device_manufacturer | [:ManufacturerFn, :ElectronicDevice] | Mx8Ngh4rvkpzWpwpEbGdrcN5Y29ycB4rvViQlZwpEbGdrcN5Y29ycA |
| **Marburg_Virus** | **MarburgVirus** | MarburgVirus | Mx4rwS0NhpwpEbGdrcN5Y29ycA |
| **Measles_Virus** | **MeaslesVirus** | MeaslesVirus | Mx4rt2u-8rYREdeT8QACs6hPlA |
| MediterraneanSpottedFever_Bacterium | RickettsiaConorii | RickettsiaConorii | Mx4rwIE5IpwpEbGdrcN5Y29ycA |
| **MetaTarsal** | **Metatarsal** | Metatarsal | Mx4rwOQVFZwpEbGdrcN5Y29ycA |
| Misses__jeans | Jeans_used_by_female_teenagers | [:ArtifactTypeForUserTypeFn, :Jeans, [:FemaleFn, :HumanTeenager]] | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rvgHis5wpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA |
| Misses__long_pants | Long_pants_used_by_female_teenagers | [:ArtifactTypeForUserTypeFn, :LongPants, [:FemaleFn, :HumanTeenager]] | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rvVjdBJwpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA |
| Misses__pants | Pair_of_pants_used_by_female_teenagers | [:ArtifactTypeForUserTypeFn, :Pants, [:FemaleFn, :HumanTeenager]] | Mx8Ngx4rvlk9EZwpEbGdrcN5Y29ycB4rwPvIyJwpEbGdrcN5Y29ycB8Ngh4rwQwX_pwpEbGdrcN5Y29ycB4rvViQtJwpEbGdrcN5Y29ycA |
| **MonkeyPox** | **Monkeypox** | Monkeypox | Mx4rwKClDpwpEbGdrcN5Y29ycA |
| **MonkeyPox_Virus** | **MonkeypoxVirus** | MonkeypoxVirus | Mx4rv9SKGJwpEbGdrcN5Y29ycA |
| **Mumps_Virus** | **MumpsVirus** | MumpsVirus | Mx4rt2vmALYREdeT8QACs6hPlA |
| NCAABasketballTournament_Men | NCAAMensDivision1BasketballChampionshipTournament | NCAAMensDivision1BasketballChampionshipTournament | Mx4rvr2NKpwpEbGdrcN5Y29ycA |
| **NasoPharynx** | **Nasopharynx** | Nasopharynx | Mx4rwUPoDJwpEbGdrcN5Y29ycA |
| **Oropouche_Virus** | **OropoucheVirus** | OropoucheVirus | Mx4rvkLJ45wpEbGdrcN5Y29ycA |
| OxyphobicPhysiology | OxyphobicBLO | OxyphobicBLO | Mx4rN6ew7HS-EdaAAACgyZzFrg |
| Polyploid | PolyploidOrganism | PolyploidOrganism | Mx4rxA1EDHS-EdaAAACgyZzFrg |
| ProteaseInhibitorDrugClass | ProteaseInhibitor | ProteaseInhibitor | Mx4rUKRDPN1OQdacecIas_fL_Q |
| **Rabies_Virus** | **RabiesVirus** | RabiesVirus | Mx4rvifi15wpEbGdrcN5Y29ycA |
| **RiftValleyFever_Virus** | **RiftValleyFeverVirus** | RiftValleyFeverVirus | Mx4rvbP5JZwpEbGdrcN5Y29ycA |
| Sequel | Sequel_CW | Sequel-CW | Mx4rj5pyBSzGEdiUgwAH6RYvSQ |
| Solid_plastics | Solid_plastic | [:SolidFn, :Plastic] | Mx8Ngh4rwPzX0JwpEbGdrcN5Y29ycB4rvVj0lpwpEbGdrcN5Y29ycA |
| Tetraploid | TetraploidOrganism | TetraploidOrganism | Mx4r-i9trnS9EdaAAACgyZzFrg |
| TouchSensitiveScreen | Touchscreen | Touchscreen | Mx4rvVionJwpEbGdrcN5Y29ycA |
| Triploid | TriploidOrganism | TriploidOrganism | Mx4rzYVdynS6EdaAAACgyZzFrg |
| **YellowFever_Virus** | **YellowFeverVirus** | YellowFeverVirus | Mx4rwQfSV5wpEbGdrcN5Y29ycA |

### Changed Cyc names that both exists in Umbel

Table shows Cyc term names, that was changed across OpenCyc versions (have the same Cyc id) and both are present in Umbel ontology.

| Cyc name 2008 | Cyc name 4.0 |
| --- | --- |
| Address_LocationDesignator | Address_PhysicalLocationDesignator |
| AerobicPhysiology | AerobicBLO |
| Airliner | CommercialAirliner |
| AnaerobicPhysiology | AnaerobicBLO |
| Antihypertensive_Drug | AntihypertensiveDrugSubstance |
| Archaebacteria_Division | Archaea |
| Bankruptcy | BankruptcyProceeding |
| Biopolymer | BiopolymerMolecule |
| Bomb_Homemade | HomemadeBomb |
| CathodeRayTube | CRTDisplay |
| Chromosome | EukaryoticChromosome |
| ChromosomeMovesToPole | SisterChromosomeMovesToPole_Mitosis |
| Condensing | Condensation |
| ConsumerElectronics | ConsumerElectronicDevice |
| DengueFever_Virus | DengueFeverVirus |
| Diploid | DiploidOrganism |
| Electrocution | Electrocution_Execution |
| Enzyme | EnzymeMolecule |
| Fermented | FermentedStuff |
| FoodDrinkAndIngredients | FoodOrDrinkOrIngredient |
| HIV | HumanImmunodeficiencyVirus |
| HIVPositive | HIVInfection |
| HantaVirus | Hantavirus |
| Haploid | HaploidOrganism |
| Hexaploid | HexaploidOrganism |
| HistoricHuman | HistoricFigure |
| JapaneseEncephalitis_Virus | JapaneseEncephalitisVirus |
| Kareteka | Karateka |
| LightBulbIncandescent | LightBulb_Incandescent |
| Louping_Ill_Virus | LoupingIllVirus |
| LymphocyticChoriomeningitis_Virus | LymphocyticChoriomeningitisVirus |
| Marburg_Virus | MarburgVirus |
| Measles_Virus | MeaslesVirus |
| MediterraneanSpottedFever_Bacterium | RickettsiaConorii |
| MetaTarsal | Metatarsal |
| MonkeyPox | Monkeypox |
| MonkeyPox_Virus | MonkeypoxVirus |
| Mumps_Virus | MumpsVirus |
| NCAABasketballTournament_Men | NCAAMensDivision1BasketballChampionshipTournament |
| NasoPharynx | Nasopharynx |
| Oropouche_Virus | OropoucheVirus |
| OxyphobicPhysiology | OxyphobicBLO |
| Polyploid | PolyploidOrganism |
| ProteaseInhibitorDrugClass | ProteaseInhibitor |
| Rabies_Virus | RabiesVirus |
| RiftValleyFever_Virus | RiftValleyFeverVirus |
| Sequel | Sequel_CW |
| Tetraploid | TetraploidOrganism |
| TouchSensitiveScreen | Touchscreen |
| Triploid | TriploidOrganism |
| YellowFever_Virus | YellowFeverVirus |


### OpenCyc 4.0 mappings to Umbel conflicts

#### Links to Umbel

Problems: some Cyc mappings on the semantic web endpoint (sw.opencyc.org) end with and
underscore '_' e.g. [sexist](http://sw.opencyc.org/concept/Mx8Ngh4rwBtg95wpEbGdrcN5Y29ycB4rwUOJDJwpEbGdrcN5Y29ycA), which is a bug on the OpenCyc side.

#### Cyc terms, that map to the same Umbel concept

| Cyc | Umbel | Decision |
|-----|-------|---|
| SportSeason | SportsCompetition | Cyc SportSeason should map to Umbel SportSeason |
| SportsCompetition | SportsCompetition | It is ok |

#### Probably wrong mapped

There are some Cyc terms, that map to Umbel concepts, however exist another Umbel concept with the same name as Cyc term and vice versa.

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

## Proposed works

Check parents after mapping. It will increase number of ambiguous/missing mappings.