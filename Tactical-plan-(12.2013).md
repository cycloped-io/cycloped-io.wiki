## In progress

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|
| | `map-missing-categories` | [Apply global heuristics](/structureddynamics/wikipedia-umbel/issues/27) | Coverage of article mapping extended |
| | `compound-categories` | [Post-process compound categories](/structureddynamics/wikipedia-umbel/issues/30) | More specific classification for a large part of the articles | 
| | `review-categories` | [Inspect categories and articles that lack Umbel concept assignment](/structureddynamics/wikipedia-umbel/issues/23) | Identification of Wikipedia categories that were not mapped to Umbel concepts | 
| | `pattern-classification` | [Use patterns to classify articles](/structureddynamics/wikipedia-umbel/issues/57) | Extended coverage of the mapping |
| | `dbpedia-mapping` | [Review and mapping of DBpedia types to Umbel concepts](/structureddynamics/wikipedia-umbel/issues/45) | direct mapping of DBpedia types to Umbel concepts |
| | `dbpedia-assign` | [Assign DBpedia types-based concepts to articles](/structureddynamics/wikipedia-umbel/issues/62) | Articles with Umbel concepts assigned (via DBpedia) |
| | `consolidate-datasets` | [Consolidate datasets](/structureddynamics/wikipedia-umbel/issues/71) | All  produced data are better documented |
| | `complete-mappings` | [Complete initial mapping](/structureddynamics/wikipedia-umbel/issues/72) | Final mapping files will be posted |



## Current tasks - April

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|
| [46](/structureddynamics/wikipedia-umbel/issues/) [49](/structureddynamics/wikipedia-umbel/issues/) [64](/structureddynamics/wikipedia-umbel/issues/) [65](/structureddynamics/wikipedia-umbel/issues/65) | `identify-special` | [Identify Wikipedia special pages](/structureddynamics/wikipedia-umbel/issues/73) | List of special pages in Wikipedia that should be excluded from classification |

## Ready for a review

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|


## Prepared for a review

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|
| | `assign-categories` | [Assign Umbel concept to Wikipedia article based on `combine-mappings` and `indentify-parent`](/structureddynamics/wikipedia-umbel/issues/26) | Wikipedia articles with assigned Umbel concepts | 
| | `local-mapping` | [Automatically assign Wikipedia categories to Umbel concepts with local heuristics](/structureddynamics/wikipedia-umbel/issues/20) | Extend coverage of manual mapping |
| | `sentence-parse` | [Parsing of first sentences in Wikipedia articles](/structureddynamics/wikipedia-umbel/issues/5) | first sentences with most probable category names identified |
| | `fix-plural-singular` | [Fix plural/singular category name head assignment](/structureddynamics/wikipedia-umbel/issues/29) | Extended coverage of the mapping | 
| | `identify-category-parent` | [Identify parent **semantic** Wikipedia categries](/structureddynamics/wikipedia-umbel/issues/24) | Too specific Wikipedia categories mapped to Umbel concepts |


## Done

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|
| [15](/structureddynamics/wikipedia-umbel/issues/15) | `category-filter` | [Filter administrative categories](/structureddynamics/wikipedia-umbel/issues/15) |  non-semantic categories are filtered out |
| [1](/structureddynamics/wikipedia-umbel/issues/1) | `wm-extraction` | [Extraction of Wikipedia data with Wikipedia Miner](/structureddynamics/wikipedia-umbel/issues/1) | CSV files containing [important Wikipedia data](Wikipedia-miner-summary-files) |
| [6](/structureddynamics/wikipedia-umbel/issues/6), [50](/structureddynamics/wikipedia-umbel/issues/50) | `dump-parse` | [Parse Wikipedia SQL dumps](/structureddynamics/wikipedia-umbel/issues/6) | most accurate category-article links |
| [2](/structureddynamics/wikipedia-umbel/issues/2) | `wm-load` | [Loading of extracted Wikipedia data to specialized database (ROD)](/structureddynamics/wikipedia-umbel/issues/2) | fast and flexible access to Wikipedia data|
| [4](/structureddynamics/wikipedia-umbel/issues/4) | `category-parse` | [Parsing of Wikipedia category names with full English parser](/structureddynamics/wikipedia-umbel/issues/4) | category names with proper syntactic heads |
| [53](/structureddynamics/wikipedia-umbel/issues/53) [54](/structureddynamics/wikipedia-umbel/issues/54) | `clean-categories` | [Cleaning of category names](/structureddynamics/wikipedia-umbel/issues/28) | Extended coverage of the mapping | 
| [36](/structureddynamics/wikipedia-umbel/issues/36) | `review-eponymous` | [Identify eponymous categories (i.e. categories with corresponding article)](/structureddynamics/wikipedia-umbel/issues/36) | Auxiliary data that are used during the mapping of the categories |
| [21](/structureddynamics/wikipedia-umbel/issues/21) | `combine-category-mappings` | [Combine Wikipedia category-to-Umbel concept mapping from SD and A. Pohl](/structureddynamics/wikipedia-umbel/issues/21) | category-to-concept mapping|
| [3](/structureddynamics/wikipedia-umbel/issues/3) | `dbpedia-load` | [Processing DBpedia data](/structureddynamics/wikipedia-umbel/issues/3) | some important data that are not extracted by WM |
| [59](/structureddynamics/wikipedia-umbel/issues/59)  | `umbel-cyc-mapping` | [Map Cyc concepts to Umbel concepts](/structureddynamics/wikipedia-umbel/issues/59) | Mapping between Cyc and Umbel concepts |
| [22](/structureddynamics/wikipedia-umbel/issues/22) | `review-cyc-umbel` | [Review missing concepts in Cyc that are present in Umbel](/structureddynamics/wikipedia-umbel/issues/22) | list of Umbel concepts that should be transfered to Cyc |


## Backlog

[[Tactical plan overview (12.2013)]]

| Issues | Code |  Description | Result |
|---------|------|--------------|--------|
| **April** | | | |
| | `map-disambig` | Map disambiguation pages to Umbel concepts | Disambig pages to concept mapping |
| | `assign-disambig` | Assign disambig-based Umbel concepts | Wikipedia articles with assigned concepts (via disambig) |
| | `name-parentheses-stats` | Compute statistics regarding parentheses usage in article names | Support for decision regarding name mapping | 
| | `map-name` | Map types indicated in article names (in parentheses) to Umbel concepts | Mapping between name-types and concepts|
| | `assign-name` | Assign name-based Umbel concepts | Wikipedia articles with assigned concepts (via article name) |
| | `conflict-resolution` | [Resolution of conflicts generated by different mapping methods](/structureddynamics/wikipedia-umbel/issues/25) | final assignment of Umbel concepts to Wikipedia articles |
| | `semi-validation` | Validation of the results obtained in `conflict-resolution` | precision/recall metrics of the results |
| | `semi-final-stats` | Compute coverage and precision statistics and error analysis for the mapping effort | Progress report |
| **May** | | | |
| | `sentence-disambiguate` | [Disambiguation of expressions identified in `sentence-parse` against Umbel concepts](/structureddynamics/wikipedia-umbel/issues/31) | Wikipedia articles with assigned Umbel concepts (via first sent.) |
| | `review-sentence` | [Review mapping of sentence heads to Umbel concepts](/structureddynamics/wikipedia-umbel/issues/32) | Identification of popular heads that were not mapped | 
| | `map-missing-sentence` | [Map most popular sentence heads to Umbel types](/structureddynamics/wikipedia-umbel/issues/33) | Extend coverage of `sentence-disambiguate` | 
| | `infobox-mapping` | [Review and mapping of infoboxes to Umbel concepts](/structureddynamics/wikipedia-umbel/issues/43) | direct mapping of infoboxes that will be used in article classification |
| | `infobox-assign` | [Assign infobox-based concepts to articles](/structureddynamics/wikipedia-umbel/issues/44) | Articles with Umbel concepts assigned (via infoboxes)
| | `map-lists` | [Map list pages to Umbel concepts](/structureddynamics/wikipedia-umbel/issues/47) | Wikipedia list page to concept mapping |
| | `assign-lists` | [Assign list-based Umbel concept](/structureddynamics/wikipedia-umbel/issues/48) | Wikipedia articles with assigned concepts (via lists) |
| | `text-classifier` | Train a text classifier for SuperTypes | Text-only classification for articles | 
| | `assign-super-type` | Assign SuperType for poorly-developed articles | Extended coverage of classification |
| | `super-type-resolution` | Select specific reference concepts for poorly-developed articles | Improved depth of classification |
| | `final-validation` | Validation of final results, broken down into well and poorly-developed articles | precision/recall metrics |
| | `final-stats` | Compute final coverage and precision stats and error analysis for the mapping effort | Final statistical report |
| | `final-documentation` | Consolidate methodology approaches and task documentation into a final documentation in sequence of all approaches and results from the effort | Final documentation report |
| **Unassigned** | | | |
| | | Investigate probabilistic-logic approach  | |
| | | Review and expand mapping between schema.org and Umbel | |
| | | Use cross-lingual data to identify prominent categories and mapping improvement | |
| | | Use cross-lingual data to extend mapping coverage | |
| | | parse stub-like categories | |


