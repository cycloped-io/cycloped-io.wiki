By parsing the category names, we will be able to precisely identify the syntactic heads of the names, thus properly indicate the word or expression that describes the category the best. This will allow to identify the semantic parent of the category or will be the basis for mapping the category names to Umbel types.

## Tools

Stanford Parser - http://nlp.stanford.edu/software/lex-parser.shtml

```bash
java -Xmx4g -cp stanford-parser.jar:stanford-parser-3.2.0-models.jar 
edu.stanford.nlp.parser.lexparser.LexicalizedParser -outputFormat "oneline, typedDependencies" 
-outputFormatOptions "markHeadNodes" -sentences newline -retainTmpSubcategories 
edu/stanford/nlp/models/lexparser/englishPCFG.ser.gz [FILE]
```