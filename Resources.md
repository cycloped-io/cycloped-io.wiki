This page contains links to resources used to determine the mapping. It also contain description and configuration of tools used to process these resources.

### Wikipedia Dumps

[[Wikipedia dumps]]

http://dumps.wikimedia.org/

The primary file is "pages-articles.xml.bz2"

e.g. http://dumps.wikimedia.org/enwiki/20131001/enwiki-20131001-pages-articles.xml.bz2

You can download the latest dumps for a selected Wikipedia edition using the [download script](/structureddynamics/wikipedia-umbel/tree/master/rlp#download).

### DBpedia

* [dumps](http://wiki.dbpedia.org/Downloads39)
* [ontology](http://mappings.dbpedia.org/index.php/Main_Page)
* [SPARQL endpoint](http://dbpedia.org/sparql)

### Cyc - DBpedia ontology mapping

* from sw.opencyc.org 
 * `file master:data/cyc-dbpedia-ontology/from_sw.opencyc.org.txt`
* manual mapping of some remaining classes 
 * `file master:data/cyc-dbpedia-ontology/from_manual_mapping.txt`
* missing mappings 
 * `file master:data/cyc-dbpedia-ontology/missing_mappings.txt`

### Wikidata dump

http://dumps.wikimedia.org/wikidatawiki/latest/

pages-articles.xml.bz2 needs parser, after unpacking weights 25GB.
However there are a lot sql files, which may have additional information.

(see also [[wikidata-description]] and [[wikidata-statistics-2013]])

### Wikitionary

Need statistics how many articles are linked to Wiktionary. There is about 21226 entries with tag "proper noun": http://en.wiktionary.org/wiki/Category:English_proper_nouns