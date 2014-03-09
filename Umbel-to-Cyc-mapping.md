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
4. Check if Umbel name was added in v. 1.04

Mapped: 26064 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_cyc_mapping.csv

Ambiguous: 30 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/ambiguous_umbel_mappings.csv

Missing: 197 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/not_present_in_cyc.csv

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

## Different automatic mapping to Cyc mapping: 15

Many differences refers to concepts connected with `rewriteOf` relation (directed version of `equals`).

| Umbel | Cyc mapping | Automatic mapping |
| --- | --- | --- |
| Adjective | Adjective-Gradable | Adjective |
| CathodeRayTube | CRTDisplay | CathodeRayTube |
| CellularRespiration | CellularRespiration-Aerobic | CellularRespiration |
| Chromosome | EukaryoticChromosome | Chromosome |
| ChromosomeMovesToPole | SisterChromosomeMovesToPole-Mitosis | ChromosomeMovesToPole |
| ComputerMemory | ComputerHardwareMemoryStorageUnit | ComputerMemory-Abstract |
| EthylAlcohol | Ethanol | Alcohol-Compound |
| Gamete | Gamete-Mature | Gamete |
| HIV | HumanImmunodeficiencyVirus | HIV |
| Horseback_riding | [:TransportViaFn, :"Horse-Domesticated"] | HorsebackRiding |
| Illumination | [:WaveEmissionFn, :VisibleLight] | illuminationLevel |
| Membrane_Biological | BiologicalMembrane | Membrane |
| Mushroom | Mushroom-Broadly | [:StuffFn, :"Mushroom-Broadly"] |
| TCP_packet | [:TransportLayerProtocolFn, :TransmissionControlProtocol] | Packet-TCP |
| Tea | [:StuffFn, [:LeafFn, :TeaPlant]] | Tea-Beverage |

# Proposed works

Check parents after mapping. It will increase number of ambiguous mappings.