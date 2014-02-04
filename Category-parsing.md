By parsing the category names, we will be able to precisely identify the syntactic heads of the names, thus properly indicate the word or expression that describes the category the best. This will allow to identify the semantic parent of the category or will be the basis for mapping the category names to Umbel types.

## Tasks

[Parsing of Wikipedia category names with full English parser](/structureddynamics/wikipedia-umbel/issues/4)

## Approach

We use Stanford parser to parse names of categories in English Wikipedia.
Stanford parser is a statistical parser. To create sentences from category names we added a verb phrase "are good", e.g. "American politicians are good", assuming that the relevant category names should be
in plural. Tests preformed on 300 category names showed no difference in output between forms "is" and "are". It shows that, unlike link-grammar parsers, Stanford parser has no meaning of well-formedness of 
a sentence. 

Some of the names of categories include punctuation marks, commas in particular that pose serious 
problems for the Stanford Parse. Thus we removed the part after comma, in cases where the word
after the comma was used to disambiguate places (e.g. People from Chicago, Illinois). The problem 
of [category name preprocessing](category-name-simplification) is described on a separate wiki page.

## Tools and links

* Stanford Parser - http://nlp.stanford.edu/software/lex-parser.shtml
* Penn Treebank II Tags - http://bulba.sdsu.edu/jeanette/thesis/PennTags.html
* Stanford typed dependencies manual - http://nlp.stanford.edu/software/dependencies_manual.pdf

## Usage

Command and arguments used to parse category names:
```bash
java -Xmx4g -cp stanford-parser.jar:stanford-parser-3.2.0-models.jar 
edu.stanford.nlp.parser.lexparser.LexicalizedParser -outputFormat "oneline, typedDependenciesCollapsed" 
-outputFormatOptions "markHeadNodes" -sentences newline -retainTmpSubcategories 
edu/stanford/nlp/models/lexparser/englishPCFG.ser.gz [FILE]
```
Example output for one line FILE:
```
(ROOT 
  (S=H 
    (NP 
      (NP=H (JJ Natural) (NNS=H disasters)) 
      (PP (IN=H in) (NP (NNP Cape) (NNP=H Verde)))) 
    (VP=H (VBP=H are) (ADJP (JJ=H good))) (. .)))

amod(disasters-2, Natural-1)
nsubj(good-7, disasters-2)
nn(Verde-5, Cape-4)
prep_in(disasters-2, Verde-5)
cop(good-7, are-6)
root(ROOT-0, good-7)
```

### Argument -retainTmpSubcategories

> Note that using the -retainTmpSubcategories option is necessary to get the best results in the typed dependencies output recognizing temporal noun phrases ("last week", "next February").

In the test 300 category names this argument influenced one:
```
(ROOT 
  (S=H 
    (NP 
      (NNP Association) (NN football) (NNS=H clubs)) 
      (NP-TMP (CD 1927) (NN=H season)) 
    (VP=H (VBP=H are) (ADJP (JJ=H good))) (. .)))

nn(clubs-3, Association-1)
nn(clubs-3, football-2)
nsubj(good-7, clubs-3)
num(season-5, 1927-4)
tmod(good-7, season-5)
cop(good-7, are-6)
root(ROOT-0, good-7)
```

Without -retainTmpSubcategories:
```
(ROOT 
  (S=H 
    (NP (NNP Association) (NN football) (NNS=H clubs)) 
    (NP (CD 1927) (NN=H season)) 
    (VP=H (VBP=H are) (ADJP (JJ=H good))) (. .)))

nn(clubs-3, Association-1)
nn(clubs-3, football-2)
nsubj(good-7, clubs-3)
num(season-5, 1927-4)
nsubj(good-7, season-5)
cop(good-7, are-6)
root(ROOT-0, good-7)
```


Running time for 300 sentences:
```
Parsed 2188 words in 300 sentences (371.98 wds/sec; 51.00 sents/sec).

real	0m7.212s
user	0m12.841s
sys	0m0.187s
```

## Results

> Watch out about encoding. Despite of information in documentation of Stanford Parser and setting argument `-encoding utf-8`, encoding depends on system locale.

```
export LC_ALL=pl_PL.UTF-8
export LANG=pl_PL.UTF-8
export LANGUAGE=pl_PL.UTF-8
```

```
Parsed file: all_sentences [1076297 sentences].
Parsed 7745332 words in 1076297 sentences (342,05 wds/sec; 47,53 sents/sec).
```

* all categories having pages or subcategories - http://klon.wzks.uj.edu.pl/wiki-types/categories/categories.gz
* categories parsed by Stanford Parser - http://klon.wzks.uj.edu.pl/wiki-types/categories/parsed_categories.gz

# Analysis

## Searching head nouns

We wrote some methods findoong head nouns:
* using dependency to word good: nsubj(good, HEAD_NOUN)
* first noun phrase (NP) marked as head using BFS and DFS
* first noun phrase in plural using BFS and DFS

If all results was the same, it is believed to be correct. There is about [980k such category names](http://klon.wzks.uj.edu.pl/wiki-types/categories/sentences_agreed.gz). However there are false classified.
 
