### Use logistic regression text classifier

Nothman et al. in paper regarding multilingual NER consider 3 approaches towards coars-grained entity classification:
* category key-words - categories are inspected (their parents and grand-parents, and so on), if a threshold for a particular category is exceeded the appropriate type is applied; the research article contains the list of use key-words
* keyword-bootstrapping - some features (category plural heads and types identified in first sentence) are used to train a classifier that is the used to classify the articles
* text categorization - bag-of-words model taken from the first paragraph, section names, infoboxes, sidebar and taxobox is developed in supervised setting (log-linear classifier)

The authors claim that the last model performs the best (95% on coarse-types level) both in monolingual and multilingual setting. The problem connected with this approach is the need for manually type large number of example articles. However it might be overcame if we used the examples produced by the best classification methods combination (i.e. categories + infoboxes), to generate the training examples. Then a 1-versus-all (e.g. log-linear) classifier with high threshold could be used to classify the articles to coarse-grained categories. These would be checked against Wikipedia category-based classification (i.e. would take the role of infboxes in articles that lack an infobox).

Additional remarks: Nothman et al. indicate, that the classification for an article can be taken not only from its categories, but also from categories that are attached to the corresponding Wiki-category (if it exists). Although this is true only for well defined articles, such categorisation might be a valuable source for classification.