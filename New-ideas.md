=== Use logistic regression classifier

Nothman et al. in paper regarding multilingual NER consider 3 approaches towards coars-grained entity classification:
* category key-words - categories are inspected (their parents and grand-parents, and so on), if a treshold for a particular category is exceeded the appropriate type is applied, the article has a list of key-wrods
* keyword-bootstrapping - some features (category plural heads and types identified in first sentence) are used to train a classifier that is the used to classify the articles
* text categorization - bag-of-words model taken from the first paragraph, section names, infoboxes, sidebar and taxobox is developed in supervised setting (log-linear classifier)

The authors claim that the last model performs the best (95% on coarse-types level) both in monolingual and multilingual setting.