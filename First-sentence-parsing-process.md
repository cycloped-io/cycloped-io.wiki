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
  * `next2.csv` - (227,071)

# `gem install stanford-core-nlp`


# DBpedia parsing errors

* http://en.wikipedia.org/wiki/Touch_typing