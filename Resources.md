Resources links and tools used to process the resources.

## Wikipedia Dumps

http://dumps.wikimedia.org/

The file to download is "pages-articles.xml.bz2"

e.g. http://dumps.wikimedia.org/enwiki/20131001/enwiki-20131001-pages-articles.xml.bz2

## Cyc - DBpedia ontology mapping

* from sw.opencyc.org 
 * <<file master:data/cyc-dbpedia-ontology/from_sw.opencyc.org.txt>>
* manual mapping of some remaining classes 
 * <<file master:data/cyc-dbpedia-ontology/from_manual_mapping.txt>>
* missing mappings 
 * <<file master:data/cyc-dbpedia-ontology/missing_mappings.txt>>

## Wikidata dump

http://dumps.wikimedia.org/wikidatawiki/latest/

pages-articles.xml.bz2 needs parser, after unpacking weights 25GB.
However there are a lot sql files, which may have additional information.

* Now links between articles in other languages are only in wikidata. We can use representation in other languages to detect NEs (the name shouldn't be translated).
* in wikidata titles of articles aren't capitalized
* additional short description intended to disambiguation
* aliases (?)
* links (e.g. Wiktionary)
* there are statements (claims) such as "instance of", "subclass of", "part of" and much more http://www.wikidata.org/wiki/Wikidata:List_of_properties/Generic
** chosen "topic's main category" - refers to Wikipedia category

We need to make statistics how much data have these additional information.
* 13989956 item pages
* 4231192 have "main type (GND)":
** person 
** organization 
** event
** creative work 
** term 
** geographical feature  
** name (disambiguation)
* 1910735 "country" relations
* 1577428 "instance of" relations
* 1427744 "is in the administrative unit" realtions
* 1054717 have description
* 936228 have sex specified
* 818463 have Wikipedia Commons category
* 370531 "occupation (person)" realtions
* 37879 have main category
* 31373 "part of" relations
* 22686 "subclass of" realtions

## Wikitionary

Need statistics how many articles are linked to Wiktionary. There is about 21226 entries with tag "proper noun": http://en.wiktionary.org/wiki/Category:English_proper_nouns

## Wikipedia Miner

* [[Hadoop configuration]]
* [[Wikipedia miner configuration]]