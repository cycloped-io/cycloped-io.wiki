## Tasks

* [Parsing of Wikipedia category names with full English parser](/structureddynamics/wikipedia-umbel/issues/4)

## Overview

By parsing the category names, we will be able to precisely identify the syntactic heads of the names, thus properly indicate the word or expression that describes the category the best. This will allow to identify the semantic parent of the category or will be the basis for mapping the category names to Umbel types.

## Approach

We use Stanford parser to parse names of categories in English Wikipedia.
Stanford parser is a statistical parser. To create sentences from category names we added a verb phrase "are good", e.g. "American politicians are good", assuming that the relevant category names should be
in plural. Tests preformed on 300 category names showed no difference in output between forms "is" and "are". It shows that, unlike link-grammar parsers, Stanford parser has no meaning of well-formedness of 
a sentence. 

Some of the names of categories include punctuation marks, commas in particular that pose serious 
problems for the Stanford Parse. Thus we removed the part after comma, in cases where the word
after the comma was used to disambiguate places (e.g. People from Chicago, Illinois). The problem 
of [category name preprocessing](category-name-simplification) is described on a separate wiki page.

## Usage

[Links to Stanford parser and documentation](Tools#stanford-parser)

The parser is distributed as a Java .jar so it requires Java Runtime Environment. To parse 
a file containing names of categories in following lines, we used the following command:
```bash
java -Xmx4g -cp stanford-parser.jar:stanford-parser-3.2.0-models.jar 
edu.stanford.nlp.parser.lexparser.LexicalizedParser -outputFormat "oneline, typedDependenciesCollapsed" 
-outputFormatOptions "markHeadNodes" -sentences newline -retainTmpSubcategories 
edu/stanford/nlp/models/lexparser/englishPCFG.ser.gz [FILE]
```

Example output for one category name looks as follows:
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
The description of the grammatical categories and relations is provided in a [PDF parser 
manual](http://nlp.stanford.edu/software/dependencies_manual.pdf).

### Argument -retainTmpSubcategories

We have also experimented with the swithc -retainTmpSubactegories. According to the documentation:

> Note that using the -retainTmpSubcategories option is necessary to get the best results in the typed dependencies output recognizing temporal noun phrases ("last week", "next February").

In the test with 300 category names this argument influenced only one example. The results **with**
-retainTmpSubcategories:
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

The result **without** -retainTmpSubcategories:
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
Thus we didn't apply this option when parsing the remaining categories.

The running time for 300 sentences was as follows:
```
Parsed 2188 words in 300 sentences (371.98 wds/sec; 51.00 sents/sec).

real	0m7.212s
user	0m12.841s
sys	0m0.187s
```

It should be noted that in some cases, when the parser was running for a longer period of time it
crashed, due to memory problems. It is better to split the task into smaller tasks that run 
in parallel.

It should be also noted, that the parsing is influenced by some env-variables. According
to the documentation:

> Watch out about encoding. Despite of information in documentation of Stanford Parser and setting argument `-encoding utf-8`, encoding depends on system locale.

We solved this problem by modifying the environment as follows:

```
export LC_ALL=pl_PL.UTF-8
export LANG=pl_PL.UTF-8
export LANGUAGE=pl_PL.UTF-8
```

## Fix plural/singular category name head assignment

* [Fix plural/singular category name head assignment](/structureddynamics/wikipedia-umbel/issues/29)

Stanford Parser have weak methods for identifying grammatical number of nouns. We used data form Wiktionary to correct this information in syntactic trees.

We only analysed nouns (also proper) marked as heads (=H).
* If noun is marked as plural (NNS) and in Wiktionary this form is singular and not plural then fix it to singular (NN)
* If noun is marked as singular (NN) and in Wiktionary this form is plural then fix it to plural (NNS) 

This give us 1k more correctly identified heads (869601 out of 919719) and about 40k more heads labeled as plural (627951).

## Head nouns

Although the parser constructs a full parse-tree, the identification of the head noun is not
straightforward. We applied several methods for finding the head noun: 



### Using dependency to word good: nsubj(good, HEAD_NOUN)

Stanford Parser shows grammatical relations. Added suffix _are good_ generates relation *nominal subject* between word _good_ and *subject*, which should be head noun. E.g.

```
(ROOT 
  (S=H 
    (NP 
      (NP=H (JJ Natural) (NNS=H disasters)) 
      (PP (IN=H in) (NP (NNP Cape) (NNP=H Verde)))) 
    (VP=H (VBP=H are) (ADJP (JJ=H good))) (. .)))

amod(disasters-2, Natural-1)
*nsubj(good-7, disasters-2)*
nn(Verde-5, Cape-4)
prep_in(disasters-2, Verde-5)
cop(good-7, are-6)
root(ROOT-0, good-7)
```

### First noun phrase (NP) marked as head using BFS and DFS

One child of every node in structure of sentence is marked as head (`=H`). Using breadth and depth first search algorithms we find first noun phrase which is marked as head.

### First noun phrase in plural using BFS and DFS

We are focused on category names that are in plural. Applying BFS and DFS we find first plural (proper) nouns.

### After removing prepositional phrases

Two methods:
* find last nominal noun marked as head
* find last plural noun

#### Finding head noun in noun phrase

Having noun phrase as tree we go down using head mark.

If results of all the methods were the same and at least two methods give results, it was assumed that the head is identified correctly, which applies to the majority of categories, i.e. 867417 (95%).
[old 980k](http://klon.wzks.uj.edu.pl/wiki-types/categories/sentences_agreed.gz).
 
### Multiple heads

Some category names have more than one noun head, e.g. _Buildings and structures_. Algorithm uses heads identified by above methods. If they are connected by `(CC and)` or `(, ,)` then are assumed as heads. After that are selected only in plural form.

## Final notes

Stanford Parser does not seem to be best suited for the task of finding the (plural) head none of 
the category names. As it was stated, it does not have a notion of a valid/invalid sentence, thus
"is/are good" expression is not exploited. What is more some singular nones (such as mathematics)
are recognized as plurals and some plurals (such as aircraft) as singulars.

We experimented with a [link-parser](http://www.abisource.com/projects/link-grammar/) 
and the results were more promising, especially with respect
to the identification of plural head nouns. We plan to use this kind of parser to process compound
categories. This will probably simplify the name deconstruction process.

## Results
```
Parsed file: preprocessed_categories_to_parse.txt [1062632 sentences].
Parsed 7421631 words in 1062632 sentences (355,34 wds/sec; 50,88 sents/sec).
```

* [categories with at least one page or subcategory](http://klon.wzks.uj.edu.pl/wiki-types/categories/categories.gz)
* [all categories](http://klon.wzks.uj.edu.pl/wiki-types/categories/parsed_categories.gz)
* [statistics](/structureddynamics/wikipedia-umbel/wiki/Category-parsing-statistics-2013)