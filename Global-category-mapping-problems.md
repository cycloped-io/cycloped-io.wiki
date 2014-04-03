# Problems

## Wikipedia child is hypernym of parent

Wikipedia category child is not found in Cyc and noun head is used.

_Anime films_ has child _Anime television films_

_**Anime films**_ is mapped to `AnimeMovie`

_Anime television **films**_ is mapped to `Movie-CW`

Solution: If child mapping is hypernym to parent mapping then child gets parent mapping.

## Sibling categories

_Gabonese people_ has child _Gabonese women_

_**Gabonese people**_ is mapped to `GabonPerson`

_Gabonese **women**_ is mapped to `AdultFemaleHuman`

Solution: if they are not disjoint and child is mapped by only head (not full category name), maybe map to IntersectionFn ...

## Different taxonomy

_Desserts_ has child _Biscuits (British style)_

_Desserts_ is mapped to `DessertFood`

_Biscuits (British style)_ has mapping to `Biscuit`, but `Biscuit` is not a `DessertFood`

Solution: ?

## Mappings with the same support

_Indigenous filmmakers_ can be mapped to `Director-Movie` or `Producer-Movie`.

Solution: Maybe watch on `synonymousExternalConcept` to WordNet - `Director-Movie` has none, but `Producer-Movie` has `synset-film_maker-noun-1` and `synset-producer-noun-2`.

Solution 2: Use UnionFn?

## Mapping to the same concepts?

_Theatre directors_ can be mapped to `DirectorOfOrganization` and `(SubcollectionOfWithRelationFromTypeFn Person boardMembers Organization)` with the same high support (48).

Solution: Do not choose Fn collections.

## Mappings to verbs

_Biology books_ is proposed to map to `MakingAReservation` or `MakingACriminalCharge`.

## Wrongly marked as semantic parent

_Operating systems_ has child _Operating system families_, which is non semantic.

However it is marked as semantic, because **family** is a **system**.

In this case semantic relation should be removed, but it might be impossible to detect automatically. 

# Algorithm

For each category we have propositions of Cyc terms with support values from local heuristics. The second used resource is semantic parents.

## 1st phase

We propagate support values of Cyc terms to the top of categories. Every category stores sum of consistent children support values. Propagation is made if:
* parent category is generalization of child
* child category is generalization of parent

To manage this task the graph of categories is sorted topologically and reversed.

## 2nd phase

Algorithm is similar to previous one, but we start from top. For each category we choose Cyc term with the highest sum of support values. If category has semantic parents, the Cyc term needs to be consistent with them:
* parent category is generalization of child
* child category is generalization of parent if parent Cyc term was chosen by partial category name

### Potential problem

Wrongly identified semantic parent can block Cyc term assignment (because of no generalization rule).