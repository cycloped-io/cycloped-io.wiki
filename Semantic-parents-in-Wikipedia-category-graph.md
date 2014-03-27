## Tasks

* [Identify parent semantic Wikipedia categories](/structureddynamics/wikipedia-umbel/issues/24)

## Approach

The Wikipedia category system indicates that categories belong to other super-categories. This is 
the bases for the algorithm. Still not all super-categories are **semantic parents** of a given
category. Only if they are supertypes of the category, they are considered their semantic parents.
To recognize the semantic parents we use Cyc @genls@ relation. So far we apply this relation
only to head nouns of the categories, without any pre- or post-processing. So there might be 
false positives, especially since the name is not disambiguated. Still we don't expect many such
problems, since we only categorize the relationship for immediate parents of a given Wikipedia
category.

In future we plan to expand this approach by taking into account [Wordnet hyperonymy 
relations](/structureddynamics/wikipedia-umbel/issues/42). 
It will be probably restricted only to the categories that are orphaned according to the
previous approach.

## Algorithm

### Compound category names with 'and'

There is 33850 regular category names with 'and'. We have improved algorithm to identify both heads, e.g. _Buildings and structures_.

Algorithm needs to differ categories with one and two head nouns, e.g.:
* _Military **units** and **formations**_ 
* _Oil and gas **companies**_

It is done by selecting nouns, that are in plural form.

| Categories | Count |
| --- | --- |
| have 'and' not in prepositional phrase | 27198 | 
| have identified plural head noun | 26473 |
| identified 2 heads | 19038 |
| identified 1 head | 2904 |

```bash
category-mapping$ ruby utils/fix_ands.rb
```

### Finding semantic parents

For every Wikipedia category-parent relationship:

1. Find candidate Cyc terms for the child category.
2. Find candidate Cyc terms for the parent category.
3. If any Cyc candidate term of the child category and a Cyc candidate term for the parent category are in relation of generalization (genls; both directions), then it is a semantic relationship. 

```bash
category-mapping$ ruby utils/find_semantic_parents.rb -o semantic_parents.csv
```

## Future

Use another taxonomy, e.g. WordNet.

## Cycles

Cycles detection algorithm is trivial DFS remembering visited nodes. It is going up, by following 
semantic parent relationship, because that relation is not stored in the database, before the
cycles are removed.

1. For every globally not visited category run cycle detection procedure:
   * mark category as visited locally and globally
   * run procedure for every semantic parent with copy of locally visited categories as argument

```bash
category-mapping$ ruby utils/find_semantic_cycles.rb -c semantic_parents.csv
```

There were 39 cycles detected withing the semantic taxonomy of Wikipedia.

## Resolving cycles

Categories causing cycles with the decisions are documented on [[Cycles in Wikipedia taxonomy]] wiki page. Decisions are defined in [CSV file](/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/resolve_cycles.csv):
* first column - action DEL or ADD
* second column - child category
* third column - parent category

```bash
category-mapping$ ruby utils/delete_cycles.rb -c semantic_parents -r data/resolve_cycles.csv -o semantic_parents_without_cycles.csv
```

## Results

Articles having at least one plural and regular category: 3,777,885

Articles not having plural and regular categories: 588,751

| Categories without | semantic | regular and plural |
|---|---|---|
| parents | 111,980 | 28,070 |
| children | 479,730 | 415,369 |
| parents and children | 105,819 | 25,004 |

> READ: Categories without semantic parents