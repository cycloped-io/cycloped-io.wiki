These are the accumulated steps necessary in order to produce a final UMBEL v 1.10, which is the next intended release. Most of the items arise from other tasks and issues presently being undertaken. Items get added to this page as tasks get completed and issues get resolved. In those cases, reference to appropriate pages and issues is made. 

**NOTE:** Inclusion of an item in this section does not affect whether a contributing task or issue is closed or not.

**NOTE:** Unless otherwise noted, all items in this section are the responsibility of Structured Dynamics.

### A. General Presentation Items
Insofar as possible, the following items should be completed from a presentation standpoint:
* Complete definitions from OpenCyc
    * Notify Cycorp if missing
    * Added items are the responsibility of SD
* Inclusion of permanent Cyc ID for each Resource Concept
* Selective addition of new prefLabel where the OpenCyc English label is obscure.

### B. Complete Initial Mappings
The completion of issue [#72](https://github.com/structureddynamics/wikipedia-umbel/issues/72) will signal the update of the initial mappings between Wikipedia, OpenCyc and UMBEL. That will trigger the need to update UMBEL itself, according to the steps below.

### C. Correct Existing UMBEL Concepts
Existing UMBEL concepts may be duplicates, refer to older versions of OpenCyc, have incorrect mappings to OpenCyc, or other errors. Before proceeding to any additions to UMBEL, these existing problems need to be corrected.

Firstly, this entire page needs to be reviewed: https://github.com/structureddynamics/wikipedia-umbel/wiki/cyc-umbel-mapping-results-2014.

#### Ambiguous Mappings
There are [24 ambiguous mappings](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_ambiguous.csv) that are ambiguous and need manual resolution.

#### Missing Cyc Mappings
See these [195 concepts missing in Cyc](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/umbel_to_cyc_mapping_missing.csv) that are present in UMBEL. These may have been dropped in Cyc with appropriate adjustments needed in UMBEL.

#### Rename UMBEL Concepts as Appropriate
To be completed.

### D. Add New UMBEL Concepts
New UMBEL concepts arise from two circumstances: first, Wikipedia categories that are missing in UMBEL; and, second, mappings to external sources that indicate missing concepts. The specific external sources are schema.org, DBpedia ontology, and the Census ontology under development by SD.

In the first circumstance, the sources of information come from issue [#23](https://github.com/structureddynamics/wikipedia-umbel/issues/23) and issue [#27](https://github.com/structureddynamics/wikipedia-umbel/issues/23).

In the second circumstance, the missing UMBEL concepts need to be summarized based on the efforts associated with the Attributes Ontology creation:
* DBpedia classes mapping [insert file here](http://example.com)
* DBpedia properties mapping [insert file here](http://example.com)
* schema.org classes mapping [insert file here](http://example.com)
* schema.org properties mapping [insert file here](http://example.com)
* Census classes mapping [insert file here](http://example.com)
* Census properties mapping [insert file here](http://example.com).

#### Complete New Concept Entry
All newly identified UMBEL concepts need to be matched against OpenCyc. If there is a match, the appropriate OpenCyc information and annotations need to be added to the UMBEL concept definitions. If there is **NOT** a match, then each new UMBEL concept needs to be characterized according to:
* subClass placement in the UMBEL ontology
* prefLabel
* description
* altLabels
* editor note annotation indicating no present match in OpenCyc.

### E. Update Cyc Concepts
**NOTE:** By definition, certain Attributes Ontology categories or SuperTypes are unique to UMBEL and (likely) have no counterparts in Cyc. These concepts are excluded from the remaining considerations in this section. 

There are three main steps associated with updating the Cyc concepts.

#### 1. Update Existing Mappings
Where UMBEL assignments changed due to steps above, collate these changes for communication to Cycorp for its own Cyc-UMBEL mappings.

#### 2. Add New Mappings
**ANY** of the efforts above that result in adding a new UMBEL concept needs to be inspected in relation to existing OpenCyc concepts. If those exist, a listing of new UMBEL mappings to existing OpenCyc concepts needs to be assembled and the UMBEL concept needs to be annotated appropriately. This listing of new mappings needs to be communicated to Cycorp (issue [#69](https://github.com/structureddynamics/wikipedia-umbel/issues/69)).

#### 3. Communicate Missing Potential Mappings
**ANY** of the efforts above that result in adding a new UMBEL concept needs to be inspected in relation to existing OpenCyc concepts. If an existing OpenCyc concept does not exist, this listing needs to be communicated to Cycorp (issue [#69](https://github.com/structureddynamics/wikipedia-umbel/issues/69)).

In many of these instances, the gap likely occurs because there is a functional concept in OpenCyc, but not a true concept. If so and that is known, that fact should also be collected and communicated to Cycorp.