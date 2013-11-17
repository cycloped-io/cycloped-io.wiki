# temp

# Prepare data

1. ttl.rb reads `short_abstracts_en.ttl` and outputs two files:
  * `resources` - titles of pages
  * `abstracts` - abstracts of corresponding pages

2. Find first sentences of abstracts: `java -cp stanford-parser.jar:. Sentences abstracts > abstracts_first`

3. Join corresponding lines in files: `ruby join_lines.rb resources abstracts resources_abstracts.csv`

4. Join corresponding lines in files: `ruby join_lines.rb csv resources_abstracts.csv normal abstracts_first resources_abstracts_first.csv`

# Filter

1. Find entries with defined words in first sentences: `ruby filter1.rb`
  * `ok1.csv` - (3,742,515)
  * `next1.csv` - abstracts needed further analysis (261,963)

2. Remove brackets:
  * `ok2.csv` - (14,941)
  * `next2.csv` - (247,022)
    * 18514 "List"
    * 8511 "season"
    * 8136 "team"
    * 5495 "Olympics"
    * 4196 "Championship"
    * 1988 "discography"
    * 1894 "railway station"

> Despite of category names parsing we should also find heads in all article titles.

> `gem install stanford-core-nlp`

3. Fixing sentence segmentation by joining short sentences.

There is about 7000 sentences with only one word.
Minimal number of words in sentence is 2 (without counting words in name of entitle).

There was an idea: join sentences until you have some verb. However Stanford POS tagger makes a lot of errors. Maybe using list of all verbs will be better.

  * `ok3.csv` - (12,201)
  * `next3.csv` - (213,339)
    * 9,454 - `TITLE+' (is|are|was|were|refer|refers|describe|describes)`
    * 16,614 - `TITLE+' ?,`
    * 74,285 - `(is|are|was|were|refer|refers|describe|describes)` in second sentence
  * `bad3.csv` - abstracts shorter than 2 words (21482)

> memory leak?

# DBpedia parsing errors

* http://en.wikipedia.org/wiki/Touch_typing