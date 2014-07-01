We want to find corresponding Umbel concepts for article by parsing the introductory
sentences of the articles.

## Resources

### Wikipedia dump

Wikipedia creates special dumps for Yahoo "Extracted page abstracts for Yahoo" - 
http://dumps.wikimedia.org/enwiki/latest/enwiki-latest-abstract.xml

They are using simple cleaning methods with regular expressions (http://www.mediawiki.org/wiki/Extension:ActiveAbstract). It causes a lot of errors, because wikitext have to be parsed.

#### Example of an error

Cyclophora glomerata - http://en.wikipedia.org/wiki/Cyclophora_glomerata
```
{{italic title}}
{{Taxobox       
| name = Cyclophora glomerata
| image = 
| image_size = 
| image_caption = 
| image2 = 
| regnum = [[Animal]]ia
| phylum = [[Arthropod]]a
| classis = [[Insect]]a
| ordo = [[Lepidoptera]]
| familia = [[Geometridae]]
| genus = ''[[Cyclophora (moth)|Cyclophora]]''
| species = '''''C. glomerata'''''
| binomial = ''Cyclophora glomerata''
| binomial_authority = (Warren, 1903)<ref>{{cite web|title=Home of Ichneumonoidea|publisher=Dicky Sick Ki Yu|accessdate=2013|work=Taxapad|date=1997-2012|url=http://www.taxapad.com/local.php?taxonidLC=82838466}}</ref>
| synonyms =
*''Perixera glomerata'' <small>Warren, 1903</small>
*''Anisodes glomerata''
*''Prostenodes comosa'' <small>Warren, 1903</small>
*''Anisodes glomerata collusa'' <small>Prout, 1938</small>
}}
'''''Cyclophora glomerata''''' is a [[moth]] in the [[Geometridae]] family. It is found in [[New Guinea]] and on [[Seram]], [[Borneo]] and [[Sulawesi]].<ref>[http://www.mothsofborneo.com/part-10/cosymbiini/cosymbiini_3_2.php The Moths of Borneo]</ref>

==Subspecies==
*''Cyclophora glomerata glomerata'' (New Guinea, Seram, Borneo)
*''Cyclophora glomerata collusa'' <small>(Prout, 1938)</small> (Sulawesi)

==References==
{{Reflist}}
{{commons}}
{{wikispecies}}

[[Category:Animals described in 1903]]
[[Category:Cyclophora]]

{{Sterrhinae-stub}}
```

Abstract in the Wikipedia dump:
```
| synonyms =
```

The Regular expression is causing the error, because there is a nested `}}` in the template:
```php
$text = preg_replace( '#\\{\\{.*?\\}\\}#s', '', $text ); // template calls
```

### DBpedia

[DBpedia abstracts generated from Wikipedia dump from late March 2013](http://downloads.dbpedia.org/3.9/en/short_abstracts_en.ttl.bz2)

There is about 20k missing abstracts out of 4M articles (0.5%), half of them are lists and date-related lists of events.

#### Examples

##### Empty abstracts

Wiktionary redirects:
* http://en.wikipedia.org/wiki/Ttul
* http://en.wikipedia.org/wiki/Account_suicide
* http://en.wikipedia.org/wiki/LYLAB

Potentially valuable Articles without abstracts:
* http://en.wikipedia.org/wiki/Forms_of_energy
* http://en.wikipedia.org/wiki/Coats_of_arms_of_Cyprus
* http://en.wikipedia.org/wiki/Generalized_Jacobian
* http://en.wikipedia.org/wiki/Solomonari
* http://en.wikipedia.org/wiki/Hungen
* http://en.wikipedia.org/wiki/A
* http://en.wikipedia.org/wiki/Anarchism

##### Errors

Parsed list pages:
* http://dbpedia.org/page/List_of_anthropologists
* http://dbpedia.org/resource/Index_of_economics_articles

Others:
* http://dbpedia.org/resource/Japanese_proverbs

## Parsing

### Data preparation

1. [extract_abstracts_from_dbpedia.rb](/structureddynamics/wikipedia-umbel/blob/master/first-sentence-parsing/utils/extract_abstracts_from_dbpedia.rb) reads `short_abstracts_en.ttl` and outputs two files:
  * `resources` - titles of pages
  * `abstracts` - abstracts of corresponding pages

2. Find first sentences of abstracts: `java -cp stanford-parser.jar:. Sentences abstracts > abstracts_first`

3. Join corresponding lines in files: `ruby join_lines.rb resources abstracts resources_abstracts.csv`

4. Join corresponding lines in files: `ruby join_lines.rb csv resources_abstracts.csv normal abstracts_first resources_abstracts_first.csv`

### Tokenization

We used Stanford Tokenizer (http://nlp.stanford.edu/downloads/tokenizer.shtml) to divide abstracts into sentences and focus only on first.

| Number of words | Number of sentences | 
|---|---|
| 0 | 19898 |
| 1 | 6066 |
| 2 | 3690 |
| 3 | 5614 |
| 4 | 6806 |
| 5 | 8463 |
| 6 | 28732 |
| 7 | 44935 |
| 8 | 54355 |

The most common words in first sentences:

| Word | Number of sentences | 
|---|---|
| is | 2806141 |
| was | 857207 |
| are | 99017 |
| were | 49205 |
| refer | 16064 |
| refers | 15973 |
| describe | 3151 |
| describes | 3866 |

Number of sentences not having words mentioned above: 261963 (6.5%).

Tokenizer make errors while determining sentence boundaries. By merging first two sentences in case of not having above words we can reduce this amount to 152279 (3.8%). Other approach may be joining sentences while not having verb in first one.

> Creating file with sentences in new lines for Stanford Parser remember about removing new lines form sentences and other special characters, i.e. U+2029.

###

Used preparation filters as regular expressions (with occurrences):
* `(+.*?\)+` - (multiple) parentheses (1314792)
* `\(.*` - unclosed parentheses (1319568)
* `(Listen)?\/.*?\/` - pronunciation (10105)
* `.*?\[edit\]` - error with HTML parsing (1011)
* ` ?\[+.*?\]+` - square brackets (5250)
* ` ?\{+.*?\}+` - curly brackets (3499)
* `.*?(\||\})\}` - curly brackets (4610)
* `\{{2,}.*` - multiple curly brackets (3356)
* `^[^ ]*?\]{2,} ?` - multiple square brackets (679)
* `Error: Image is invalid or non-existent\.` - error (150)

1331730 sentences were filtered.

### Ideas

* every sentence should end using dot
* after 'to be' may be some verb, e.g. 'was born'
* minimal number of words is 2 (excluding title words and 'the')
* every sentence should have verb
* other definition formats:
  * using comma (,) without verb, e.g. 'Apple, fruit'
  * using dash (-), e.g. 'Apple - fruit'
* remove brackets
* Stanford-parser can't parse too long sentences
* some of sentences starting form 'to be'