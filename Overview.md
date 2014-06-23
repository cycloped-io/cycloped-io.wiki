## Introduction

The aim of this project is providing classification for Wikipedia articles. This classification should identify for each valuable Wikipedia article at least one concept from Umbel, that is a semantic category of the article. Since Wikipedia contains descriptions of both individuals and collections, this relation is interpreted as `isa` (instance-of) or `genls` (generalization) relation. The classification will also provide ontological types for the articles (i.e. individual/collection distinction) so the relation can be properly interpreted.

## Cyc and Umbel

[Cyc](http://cycorp.com/cyc) ontology is a long-running effort of creating an ontology that will capture
common-sense knowledge and allow for making sophisticated inferences using that knowledge.
[Umbel](http://umbel.org) is a more light-weight ontology, that is based on Cyc. It doesn't contain
all the concepts that are present in Cyc (especially instances) and doesn't come with a sophisticated
inference engine, but is also fully open and easier to work with.

The effort is primarily geared towards creation of classification of the Wikipedia articles into Umbel.
This will give the ontology the instances of the concepts. But due to the fact, that Cyc is equipped
with the sophisticated inference engine with extensible API, we use Cyc as a primary resource during
the mapping effort. 

There are some problems, however. First of all there is no official mapping between Cyc concepts
and Umbel concepts. Although they share names, some changes done both to Umbel and Cyc caused
these ontologies to slightly diverge. So we have to [recreate the mapping](Umbel-to-Cyc-mapping).
What is more some new concepts should be introduced both to Umbel and Cyc and any inconsistencies
should be removed. The next version of Umbel will be supplemented with the official Cyc-Umbel mapping
and we expect that no similar issues will arise in future.

When the mapping is available we will always produce results that use both Cyc and Umbel terminology,
since the translation between them should be straight-forward.

## Data extraction

In order to achieve the above goal, the Wikipedia data has to be properly processed. There are many sources of classification information in Wikipedia articles. But there are also many projects aimed at extraction of the relevant data:
* [[Wikipedia dumps]]
* [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz)
* [DBpedia extraction framework](/dbpedia/dbpedia)
* YAGO extraction framework - probably not available for public
* [Wikiprep](http://www.cs.technion.ac.il/~gabr/resources/code/wikiprep/)
* [wmlib](https://pypi.python.org/pypi/mwlib)
* [Wikidata](http://www.wikidata.org/wiki/Wikidata:Main_Page) (this does not allow for extraction, but stores the Wikipedia-relevant data in structured format)

We use [[Wikipedia dumps]] as our primary data source. The data in Wikipedia SQL files is most up-to-data
and some of the important links (e.g. between articles and categories) are only directly present in
SQL dumps. We extract the data using our [own SQL parser](/structureddynamics/wikipedia-umbel/tree/master/sql-parser) and then feed the [results](Download#sql-extraction-results) into Ruby Object Database.

We use [Wikipedia Miner](http://wikipedia-miner.cms.waikato.ac.nz/) (WM) as our secondary extraction framework. Although the program is no longer actively developed, it works quite good. It uses [Apache Hadoop](http://hadoop.apache.org/) to process the data in parallel. Although its [configuration](hadoop-configuration) is not as simple, the speed gains are worth that effort. On the other hand the configuration of WM is [rather simple](wikipedia-miner-configuration). The [output](Download#wikipedia-miner-extraction-results) of the extraction are [CSV files](wikipedia-miner-summary-files), which contain many useful informations. These data are used
as supplementary source of information, especially about stats concerning link usage.

We also use [DBpedia](http://dbpedia.org) as a source of auxiliary data. Since the extracted data
are provided on regular base we do not run the DBpedia extraction framework, but use ready-made
[data dumps](http://wiki.dbpedia.org/Downloads39) (v. 3.9) in a form of RDF-triples. In some
cases we use the data directly, e.g. by parsing the RDF dumps with 
[Ruby tools for RDF](https://github.com/ruby-rdf/rdf). 
In the case of larger data sets we use [Virtuoso server](http://virtuoso.openlinksw.com/). 
Its installation is described on 
[external tools](/structureddynamics/wikipedia-umbel/wiki/Tools#virtuoso-installation) page.

## Data storage

We use two means for storing data processed during the mapping:

* CSV files
* Ruby Object Database

CSV files have several important features: they are easy to process with text-oriented tools, 
easy to inspect manually, the format is simple and very well known. That's why the results of intermediate
steps are kept in CSV files.

However CSV files are not suited for tasks which require inspection of related data, let alone tree-like
structures which are ubiquitous in Wikipedia (e.g. category children-parents, article-category 
assignments, etc.) The most popular way of storing such data is via relational database. However, if the
data are much inter-related (fact very common in text processing), SQL DBs become too slow. 
Also the overhead required for parsing SQL commands and transmission data via socket slows down the
communication. From the other hand, high-level access to the data greatly reduces the development time
especially in research settings. Thus an ORM would be highly desired in this research, but it introduces
additional performance hit.

To overcome these problems [Ruby Object Database](/apohllo/rod) (ROD) was developed. The database is not
relational and is run in the same process as the script that processes the data. It provides
very hight-level object-oriented interface to the data. It should be noted, however, that the
data is not normalized, thus any bidirectional relation is loaded and stored twice in the DB.

The database can be run within a Ruby console, thus it allows for SQL-client-like programming
experience, e.g. to print the names of the first child of administrative categories we do as follows:

```ruby
Category.each{|c| puts c.children.first.name if c.administrative? && c.children.count > 0 }
```

ROD provides alternative means for storing and inspecting the Wikipedia data and is preferred 
if the data processing requires calls to related information (like child-parent relationships). 
Due to historical reasons, the database namespace is `Rlp::Wiki` which will be eventually changed
to `Wikipedia`. Check out [subproject description](/structureddynamics/wikipedia-umbel/tree/master/rlp)
to find out how to load and manipulate the data.

## Wikipedia categories

[[Wikipedia categories]] seem to be the most promising source for the semantic classification. The well known assumption about them (credits to Suchanek) is that if their head is in plural, they are **semantic categories**, i.e. they are good indicators of the type of entity, that is described in the Wikipedia article. So one of the task related to classification is detection of category heads, together with their modifiers, in order to identify the most important information that is carried by the category.

An example of a semantic category is [Ships](http://en.wikipedia.org/wiki/Category:Ships). 
This category contains an article about a [powershipt](http://en.wikipedia.org/wiki/Powership). 
So we can conclude that a *powership* is a kind of *ship*.

On the other hand, there are many categories, that do not provide information on the type of the entity. First of all, there are **topical categories**, which only indicate some semantic relation (but not isa, neither genls) that might exist between the entity and the category. They are valuable for finding relevant information in Wikipedia, but are not used to classify the article. 

An example of a topical category is [Shipbuilding](http://en.wikipedia.org/wiki/Category:Shipbuilding).
It contains an article [Hawsehole](http://en.wikipedia.org/wiki/Hawsehole), but definitely a *hawsehole*
is not kind of *shipbuilding*, it's only related to shipbuilding - it is a part that is used when building
a ship.

There are also categories that are only relevant for the Wikipedia maintenance procedures. These are **administrative categories** and in most of the cases they lack information that could be used during the classification. However, there are important exceptions, e.g. **stubs**, that might indicate the entity type. So at least some of the administrative categories should be treated with care.

An example of an administrative category is [Wikipedia categories named after 
ships‎](http://en.wikipedia.org/wiki/Category:Wikipedia_categories_named_after_ships). It does not 
include any articles, but only subcategories.

So the first goal of category processing is their division into three, mutually-disjoint groups:

* semantic categories (with plural heads)
* topical categories (with singular heads)
* administrative categories (not concerned in classification)

There are also two types of categories that are important from the point of view of the classification.

**Prepositional categories** are categories that include propositional part in their names. 
This prepositional part carries supplementary information that is useful for more specific 
classification of the articles. 

An example of a prepositional category is [Ships of the Royal Swedish Navy](http://en.wikipedia.org/wiki/Category:Ships_of_the_Royal_Swedish_Navy). The articles that belong to that category describe
ships. But we also know that these ships are properties of the Royal Swish Navy, so we could 
provide some additional information for them, e.g. in a form of a non-classificational assertion. 
Still there is no simple way of converting such categories into such assertions.

**Eponymous categories** are categories that have their corresponding Wikipedia article.
As such, the information about the category (i.e. its supercategories, subcategories and articles)
can be expanded with the information about the article (i.e. its categories, alternative names,
links, etc.). This link also indicates that such category is an important one, since it has its
own article.

An example of an eponymous category is [Baritones](http://en.wikipedia.org/wiki/Category:Baritones). It 
is linked with [Baritone](http://en.wikipedia.org/wiki/Baritone). As a result, besides its own categories,
"Singers" and "Men by occupation", it can be also classified to "Voice types", "Opera terminology"
and "Pitch (music)".

It should be noted, that not all categories, that have their respective articles are linked
the same way. The canonical way is via "Cat_main" template. But many categories only indicate
the link via some introductory text in the category description (e.g. [Ship 
classes](http://en.wikipedia.org/wiki/Category:Ship_classes)) or via sorting position of the 
covered articles (e.g. [Powerships](http://en.wikipedia.org/wiki/Category:Ship_classes)). That's
why we also find article names within category names to establish new eponymy links.

### Administrative categories removal

The first step in category processing is the removal of administrative categories. They don't 
provide any classification related information, but pose serious problems for parsers, so they
are removed.

The identification of administrative categories is not straightforward. They can belong
to some specific Wikipedia categories or include special templates, that indicate their
administrative role. Also we use a set of words (such as 'articles', 'categories' etc.)
that indicate with high probability that a given category is administrative. 
The details of [administrative category identification](finding administrative categories) is
provided on a separate wiki page.

The [results](Rejected-category-statistics-2013) of blacklisting administrative categories are as follows:

* 128245 categories were marked as administrative (of about 1 million categories)
* 208717 concepts lost all their parent categories (but only 987 are regular articles, the other are
  redirects, lists, disambiguation, etc.)

[Download the list of administrative categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/administrative.csv.gz)


### Category name simplification

Before the remaining categories are parsed they are [preprocessed in order to simplify
names](Category-name-simplification) that are 
problematic for the parsers. E.g. names such as "Politicians from X, Y" pose two problems for the parser.
First of all, the comma (and other punctuation marks) confuse the parser so it is removed. Still the
processing cannot be straightforward, since comma also indicates linear constructions such as "Citis, 
towns and townships". This problem is not yet solved completely and is captured by [the relevant issue](/structureddynamics/wikipedia-umbel/issues/40).

The second problem posed by theses categories is the prepositional expression that is a part of the 
category name (cf. *prepositional categories* above). 
Although it is usually well processed by the parser, it complicates the processing
of the name of the category. When the prepositional expression is removed, much of the categories
are clustered into one name. Such name can be mapped at once making the process more robust. 
It should be noted, however, that in future we [will exploit that 
information](/structureddynamics/wikipedia-umbel/issues/28), in order to provide
more specific classification for categories with such prepositional expressions.

### Category names parsing

After the categories are pre-processed, they are [parsed using Stanford Parser](Category-parsing).
The primary
goal is to identify the syntactic head of the category name. This is done in order to extract the 
expressions that most precisely indicates the concept (e.g. Cyc term or Umbel concept) that
catches the category meaning. If that expression is in plural, it has a good chance to
be a general concept (such as dog) as contrasted with a proper name, that usually is in singular.

In our previous research we used only POS tagger to identify the words that were in plural. 
However this strategy was to simplistic and caused major errors (e.g. when two plural words were present
in the name). A full parser has a better chance to identify the correct head and as a result
correctly identify the core expression that could be mapped to the concept.

Still there are problems. First of all Stanford parser does not have any concept of valid/invalid
sentence. So parsing sentences "Dogs are good" and "Dogs is good" gives exactly the same results,
while such expressions could be used to separate plural from singular expressions in one sweep.
Moreover its noun dictionary is pretty small (if any), so words that only look like plurals (e.g. 
mathematics) are recognized as plurals and words that have the same singular and plural form
(such as aircraft) are recognized as singulars. The last problem is connected with the fact that some
proper names are in plural, e.g. United States. So in the last case even though the parser does
good job in indicating the plural head the category might be mapped to "states" which is wrong.

To overcome the first problem we plan to use a supplementary parser, e.g. a link-grammar parser.
It allows for telling apart valid expressions from invalid, thus recognizing "semantic" categories
in one step. Alternatively we can provide [lists of irregular 
nouns](/structureddynamics/wikipedia-umbel/issues/29) (e.g. taken from wikidict) to
recognize the heads that are in plural. To recognize the names that are not general concepts, we
could use mechanism for distinguishing individuals from concepts, e.g. by checking links of
their articles (if linked by eponymous category link). 

The [results of category parsing](Category-parsing-statistics-2013) are described
in detail on a separate wiki page.

### Semantic parent identification

The classification of articles into Umbel taxonomy using Wikipedia categories is based on the 
fact, that the articles belong to the respective categories and the categories are mapped to
the respective Cyc/Umbel concepts. However, since the categories are preprocessed, simplified
and not all categories have their counterparts in Umbel (Wikipedia contains approx. 1 million
categories, while Umbel only 26 thousand concepts), not all of them will be directly mapped. But the 
articles that belong to these categories has to be classified. This is why we try to extract
a taxonomy of categories from the Wikipedia category system. 

Each Wikipedia category belongs to at least one other Wikipedia category, but although in many
cases this links indicates generalization relation (e.g. "Soviet and Russian bomber aircraft" 
belongs to "Soviet and Russian military aircraft" category; we call such categories *semantic
parents* of the category in question) there are many, that indicate only
some relationship, but not (semantic) generalization. This is why the taxonomy cannot be 
taken as-is from Wikipedia. What is more there are cycles in the category graph, that has to
be removed.

To solve the first problem we marked [semantic category parents](Semantic-parents-in-Wikipedia-category-graph) using Cyc generalization relation applied on plural head nouns of category names. Still since
Wikipedia category system is much more developed, there are category heads, that doesn't have their 
counterparts in Cyc (e.g. Humorists). In future we plan to use [Wordnet to solve the problem
of missing semantic category parents](/structureddynamics/wikipedia-umbel/issues/42). 

When the semantic-parent relationships were established we used [graph-walking algorithm](/structureddynamics/wikipedia-umbel/wiki/Semantic-parents-in-Wikipedia-category-graph#wiki-cycles) to identify the cycles in the taxonomy. The identified cycles (around 40) were [removed manually](/structureddynamics/wikipedia-umbel/wiki/Cycles-in-Wikipedia-taxonomy).

As a result a bunch of taxonomies (where each category may have more than one semantic parent)
is created. Each separate taxonomy covers a subset of Wikipedia categories and is/should be rooted
in a category or a set of categories that are mapped to Cyc/Umbel concepts. This way the categories
that are not mapped directly to Umbel, inherit their classification from the most specific (grand-)parent
semantic category. As a result even articles belonging to categories whose heads are not mappable
to Cyc/Umbel may be covered by the classification, assuming the proper semantic parent relationship
was established (e.g. *humorists* -(child of)- *people* -(mapped to Umbel)- *Person*). 

### Linking eponymous concepts

In order to extend the context of a category, the categories that have their eponymous articles
are [linked with them](eponymous-category-linking). The primary source of the links are
Wikipedia templates indicating the main article for a category. But this set can be extended by
looking at the names of categories within the set of names of articles. Using redirects it
is possible to find many potential eponymous articles. Still, heuristics have to be applied, since
some of the links are invalid (e.g. Murder**ers** would be linked with Murder which is an invalid link).

It should be noted that one category may have several eponymous articles and one article may
have many eponymous categories.

### Category mapping

The mapping of categories to Cyc/Umbel concept can be done by:
* manually or semi-automatically mapping Wikipedia categories to Umbel concepts
* automatically mapping these categories to Umbel concepts

#### Manual mapping 

In previous approaches the first strategy was used. As a result we have two files
* A. Pohl mapping between Wikipedia categories and Cyc concepts
* SD mapping between Wikipedia Categories and Umbel concepts

These mappings partly overlap, but there are also some differences. The primary
being the fact, that neither Cyc nor Umbel has a full mapping to the other.
So the we had to rebuild the mapping between Cyc and Umbel
[review the differences](Umbel Cyc mapping).

Based on the mapping between Cyc and Umbel we were able to convert both mappings into 
one format and [combine the results](merging of manual mappings). 
SD mapping [turned out](Manual mapping results 2014) to be largely a subset of A. Pohl 
mapping. There were also some conflicts detected and resolved. 
The [resulting mapping](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/manual_reference_mapping.csv) serves as a manual reference mapping between Wikipedia 
categories and Cyc concepts.


#### Automatic mapping

The problem with the manual mapping is that it's not scalable. It requires substantial amount
of work, still only several thousands of distinct concepts (approx. 2-3) were mapped to Wikipedia
categories. We find this approach is suboptimal.

That's why we devised a fully automatic approach towards mapping. It assumes that the 
mapping is done in two steps:
* using [local heuristics](/structureddynamics/wikipedia-umbel/wiki/Category-mapping#wiki-local-heuristics)
* using [global (taxonomy-wide) heuristics](/structureddynamics/wikipedia-umbel/wiki/Category-mapping#wiki-global-heuristics)

##### Local support

The first step - [local support computation](automatic category mapping#local-heuristics) -
 is targeted at individual categories - we generate the list of candidate mappings,
then we filter out the concepts that don't fulfill certain requirements (e.g. are not Cyc collections
or are not mapped to nouns) and then try to disambiguate the mapping, by computing the match
between *local* neighborhood of the Wikipedia category and the corresponding Cyc concept. 
The match is verified by checking if the there is `genls` relation between child and parent
categories as well as `isa` relation between articles that belong to the category. 
All such relations are counted and treated as **support** of the candidate mapping.

##### Global support

Then we compute [global support](Automatic-category-mapping#global-support) for 
the candidate mappings. We go bottom up in the category tree
aggregating the support for each candidate mapping separately. As a result at higher levels of the
hierarchy the support for given interpretation might be much higher than computed solely on the
basis of local heuristic.

##### Global heuristic

At the end we apply a [global (taxonomy-wide) heuristic](Automatic-category-mapping#global-heuristics). 
The algorithm tries
to disambiguate and map the Wikipedia categories taking into account each Wikipedia taxonomy 
(established via semantic parents). In that case, the score for the whole set of categories in one
taxonomy is more relevant that the scores assigned to each of the categories using local heuristic.
It also allows for establishing mapping for categories, that have zero score according to local 
heuristic. 

##### Final notes

It should be noted, however, that global heuristic may not give better results than the mapping
based solely on local or global support. This is due to the fact, that the semantic parentship
is pretty loose relation while the algorithm is pretty restrictive and removes all inconsistent
mapping immediately, making some of the valid mappings to disappear.

At present it is not known which of the methods gives the best results, so each one is used
to assign the category-based Umbel concepts to the Wikipedia articels.

## Wikipedia articles

Wikipedia articles are the subject of our classification. These are the Wikipedia pages that live 
in the default namespace - the pages that most often are visited by Wikipedia users.

The structure of Wikipedia articles (from the point of view of classification) has several important
features:
* **first sentence** of an article usually can be treated as the definition of the described object
* each article should belong to **at least one category**
* article may include one or more **templates** used to display reference data in standard way (e.g. 
  references to books)
* special type of templates - **infoboxes** - are used to describe objects in semi-structured manner,
  e.g. by providing the date of birth of a person as a row in an infobox table
* some articles (approx. [10% for Wikipedia from 2013](/structureddynamics/wikipedia-umbel/wiki/Words-in-parentheses-in-article-names)) have a disambiguation information provided in parentheses

However, there are many exceptions, especially with respect to the first sentence:
* there are **list pages** that only list articles that share a type
* there are **disambiguation pages** that list objects that share the same name
* there are **redirect pages** that redirect to canonical name of the object
* there are **index of and set index** pages, which role is similar to that of categories
* there are **data pages** that only display data describing given object (e.g. melting temperature of
  a metal, etc.)

Since these pages are not regular Wikipedia pages, we wish to classify, we 
[exclude them](Identifying-special-pages) in the classification process. They are also excluded from
the coverage statistics (but this should be always indicated in the description).

### First sentence

Although it seems that extraction of the first sentences should be fairly straight-forward, the 
truth is the opposite. Since infobox templates are usually placed at the beginning of the articles,
one has to parse the templates in order to find the first sentence. Luckily, [DBpedia provides](http://wiki.dbpedia.org/Downloads39#short-abstracts) 
abstracts for the articles, that don't contain any template-related data. That's why we 
[use these abstracts](first-sentence-parsing) to extract the first sentence of the articles.

As a definition, the first sentence usually indicates the type of an entity, e.g.:

* *Michael Joseph Jackson* (August 29, 1958 – June 25, 2009) was an American **singer-songwriter**,   
  **actor**, and **businessman**. 
* In a zoological context, a *spine* is a hard, needle-like **anatomical structure**.
* *Audi AG* is a German **automobile manufacturer** that designs, engineers, manufactures and distributes 
  automobiles. 
* *Neuroscience* is the **scientific study** of the nervous system.

That information may be used to identify the Umbel concept that classifies the entity in question.

### Disambiguation information provided in parentheses

Some articles ([approx. 10%](/structureddynamics/wikipedia-umbel/wiki/Words-in-parentheses-in-article-names)) 
in their title include disambiguation information, e.g. : 
* **Anbar (town)**
* **American Media (publisher)**
* **B (programming language)**
* Cache (computing)
* Telecommunications in Georgia (country)

Some of the words in parentheses indicate the type of the object (in bold). This information might be used
as a supplementary source for classification, but as indicated by the examples in many cases that information
doesn't have to provide the direct type, but only a domain or a type of a subexpression. As a result 
we use it primarily as a supplementary source of information when disambiguating the type indicated in
the first sentence or when directly mapping the articles to Cyc terms.