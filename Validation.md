Resources
* manual
 * 1000 of manually validated classifications (2 people) already available
 * online tool which is called [[http://klon.wzks.uj.edu.pl/peacock|peacock]] used to perform the validation
 * consider mechanical Turk
* Freebase 
 * **AP** we would have to link Freebase cat-s with Cyc symbols... - this is not straight-forward
 * **PM** we have links from Freebase types to DBpedia Ontology types. We should use those. Freebase has higher type coverage as compared to DBpedia, that's why I suggested as a potential source for testing (also as a baseline for improvement, if we can find things that are not there but that we can evaluate as correct)
 * **AP** could you paste a link to the mapping?
* ISWC 2012 paper gold standard
 * Automatic Typing of DBpedia Entities
 * Aldo Gangemi, Andrea Giovanni Nuzzolese, Valentina Presutti, Francesco Draicchio, Alberto Musetti and Paolo Ciancarini
 * Paper: http://iswc2012.semanticweb.org/sites/default/files/76490065.pdf
 * Data: http://stlab.istc.cnr.it/stlab/WikipediaOntology#RDF_datasets_download
* Reuters corpus + results from Sofie (there are types attached to the extracted entities)
 * need to find link for that, still we need Reuters corpus (**AP** do you have one?)

Methods
* direct comparison of Wikipedia "definition" of the article with Cyc definition of the type
* super type (e.g. if the user selects Faraoh as not the type for Alexander the Great, then Person still should be recognized as the valid type)