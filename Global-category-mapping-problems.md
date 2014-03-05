# Wikipedia child is hypernym of parent

Wikipedia category child is not found in Cyc and noun head is used.

_Anime films_ has child _Anime television films_

_**Anime films**_ is mapped to `AnimeMovie`

_Anime television **films**_ is mapped to `Movie-CW`

Solution: If child mapping is hypernym to parent mapping then child gets parent mapping.

# Sibling categories

_Gabonese people_ has child _Gabonese women_

_**Gabonese people**_ is mapped to `GabonPerson`

_Gabonese **women**_ is mapped to `AdultFemaleHuman`

Solution: if they are not disjoint, maybe map to UnionFn ...

# Different taxonomy

_Desserts_ has child _Biscuits (British style)_

_Desserts_ is mapped to `DessertFood`

_Biscuits (British style)_ has mapping to `Biscuit`, but `Biscuit` is not a `DessertFood`

Solution: ?

# Mappings with the same support

_Indigenous filmmakers_ can be mapped to `Director-Movie` or `Producer-Movie`.

Solution: Maybe watch on `synonymousExternalConcept` to WordNet - `Director-Movie` has none, but `Producer-Movie` has `synset-film_maker-noun-1` and `synset-producer-noun-2`.

Solution: ?

# Mapping to the same concepts?

_Theatre directors_ can be mapped to `DirectorOfOrganization` and `(SubcollectionOfWithRelationFromTypeFn Person boardMembers Organization)` with the same high support (48).

Solution: Do not choose Fn collections.

# Mappings to verbs

_Biology books_ is proposed to map to `MakingAReservation` or `MakingACriminalCharge`.