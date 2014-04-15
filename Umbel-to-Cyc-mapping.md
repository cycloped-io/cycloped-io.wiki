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

## Improvement of automatic results 

We use other resources to improve the results. The first one is OpenCyc version from 2008. It can be used to determine Umbel concepts, that were removed or whose names were changed. The other resource is a list of Umbel concepts added in Umbel version 1.04, that Cyc lacks.

1. Apply Cyc mapping (OWL)
2. Apply Cyc mapping 2008 (OWL)
  * if Cyc id is not valid currently then it means that concept was deleted
3. Automatic mapping
4. Check Cyc 2008 ontology for the same name concepts
5. Check if Umbel name was added in v. 1.04

`category-mapping$ ruby utils/cyc_umbel/analyse_automatic_mapping.rb`

Also potential problems are identified and showed below.

### Resources

Cyc mapping to Umbel: 18470 - http://www.cyc.com/sites/default/files/downloads/opencyc-latest.owl.gz

Cyc mapping to Umbel 2008: 18455 - http://www.cyc.com/sites/default/files/downloads/opencyc-2008-06-10.owl.gz

Concepts added to Umbel in v. 1.04: 80 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/added_to_umbel.txt

## Results

Mapped: 26072 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping.csv

Ambiguous: 24 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_ambiguous.csv

Missing: 195 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_missing.csv

### Cyc to Umbel

If one Cyc ID have more than one Umbel concept, then we choose:
* not underscored
* Umbel concept, that is the same as Cyc term name

Cyc to Umbel: 25992 - https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/cyc_to_umbel_mapping.csv

The identified problems are discussed at [separate results page](cyc-umbel-mapping-results-2014)

## Proposed improvements

Check parents after mapping. It will increase number of ambiguous/missing mappings.