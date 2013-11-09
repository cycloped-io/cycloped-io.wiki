We want to find category of article by parsing definition in body of article.

# Resources

## Wikipedia dump

Wikipedia creates special dumps for Yahoo "Extracted page abstracts for Yahoo" - 
http://dumps.wikimedia.org/enwiki/latest/enwiki-latest-abstract.xml

They are using simple cleaning methods using regular expressions (http://www.mediawiki.org/wiki/Extension:ActiveAbstract). It causes lot of errors, because wikitext needs parser.

### Example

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

Abstract in wikipedia dump:
```
| synonyms =
```

Regular expression causing error, because of nested `}}` in template:
```php
$text = preg_replace( '#\\{\\{.*?\\}\\}#s', '', $text ); // template calls
```

# DBpedia