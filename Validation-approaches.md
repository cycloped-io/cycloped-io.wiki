Resources
* manual
 * 1000 of manually validated classifications (2 people) already available
 * online tool which is called [peacock](http://klon.wzks.uj.edu.pl/peacock) used to perform the validation
 * also consider [mechanical Turk](https://www.mturk.com/mturk/)
* ISWC 2012 paper gold standard
 * Automatic Typing of DBpedia Entities
 * Aldo Gangemi, Andrea Giovanni Nuzzolese, Valentina Presutti, Francesco Draicchio, Alberto Musetti and Paolo Ciancarini
 * [paper](http://iswc2012.semanticweb.org/sites/default/files/76490065.pdf), [data](http://stlab.istc.cnr.it/stlab/WikipediaOntology#RDF_datasets_download)
* Reuters corpus + results from Sofie (there are types manually attached to the extracted entities)
 * need to find link for that, the Reuters corpus is available
* Freebase 
 * **AP** we would have to link Freebase cat-s with Cyc/Umbel symbols... - this is not straight-forward
 * **PM** we have links from Freebase types to DBpedia Ontology types. We should use those. Freebase has higher type coverage as compared to DBpedia, that's why I suggested as a potential source for testing (also as a baseline for improvement, if we can find things that are not there but that we can evaluate as correct)
 * **AP** could you paste a link to the mapping?
* Validation methods
 * direct comparison of Wikipedia "definition" of the article with Cyc/Umbel definition of the type
 * super type (e.g. if the user selects Faraoh as not the type for Alexander the Great, then Person still should be recognized as the valid type)
 * actual permissive method is a little wrong: if something is a Person and algorithm selects Pharaoh - it is counted as true positive. Actually it can not be stated. So if genls(validation_type, algorithm_type) then it is TP.
 * there is problem with fictional characters. Definitions indicate for example `Monk`, `Robot`, `Warrior`, that are disjoint with fictional characters. It should be somehow resolved in disjoint checking or annotators should be advised.