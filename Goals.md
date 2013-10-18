## Primary goal

Provide classification for the English DBpedia resources for as many of them as possible, using the best taxonomy/ontology available, with the highest precision possible.

## Secondary goals

_Picking one of these secondary goals will give us the "differential" to sell the novelty in our paper. We should choose based on our ability to evaluate it in reasonable time._

* tell apart DBpedia resources that represent individual objects from resources that represent types
* extract taxonomy form Wikipedia categories
* decompose compound Wikipedia categories, e.g. 
 * Polish Prime Ministers -> Polish People, Prime Ministers
 * Polish Cities -> Cities + assertion about location of the City
* verification of cross-language links, by compatibility checking the assigned types in different languages
* _tell apart types from roles. Roles are things that usually have a time period and only make sense in the presense of another entity. Obama is not a President. He is a President of the United States from 2008-2016. Without the time and the second entity, the assertion that Obama is a President makes no sense. It would be nice to detect these._
* _tell apart classes from saved queries. Particularly YAGO has many of these. "Politicians from Chicago, Illinois" is not a class. It is a saved query. Politician is more like a class._
