## The development plan for the 1 stage financed by Structured Dynamics 

| Task code | Task description | Est. T | Est. start T | Est. end T | Results |
|-----------|------------------|--------|--------------|------------|---------|
| `wm-extraction` | [Extraction of Wikipedia data with Wikipedia Miner](/structureddynamics/wikipedia-umbel/issues/1) | 2w | **0w** | 2w | CSV files containing [important Wikipedia data](Wikipedia-miner-summary-files) |
| `wm-load` | [Loading of extracted Wikipedia data to specialized database (ROD)](/structureddynamics/wikipedia-umbel/issues/2) | 1d | 2w | 2w+1d | fast and flexible access to Wikipedia data|
| `dbpedia-load` | [Loading of auxiliary DBpedia data to ROD](/structureddynamics/wikipedia-umbel/issues/3) | 1d | 2w+1d | 2w+2d | some important data that are not extracted by WM (see below) |
| `dump-parse` | [Parse Wikipedia SQL dumps](/structureddynamics/wikipedia-umbel/issues/6) | 2w | 2w | 4w | most accurate category-article links |
| `category-filter` | [Filter administrative categories](/structureddynamics/wikipedia-umbel/issues/15) | 3w | 4w | 7w | non-semantic categories are filtered out |
| `category-parse` | [Parsing of Wikipedia category names with full English parser](/structureddynamics/wikipedia-umbel/issues/4) | 1w | **1w** | 2w | category names with proper syntactic heads |
| `sentence-parse` | [Parsing of first sentences in Wikipedia articles](/structureddynamics/wikipedia-umbel/issues/5) | 2w | **2w** | 4w | first sentences with most probable category names identified |
| `category-map` | Mapping of Wikipedia categories into Umbel types | 1w | **3w** | 4w | direct mapping of categories that will be used in article classification |

* dbpedia-load - auxiliary data
 * short description of the article
 * infoboxes (type in particular)