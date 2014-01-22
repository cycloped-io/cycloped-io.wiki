# Approach

Decision, if parent relation is semantic, is made on existence genls relation between theirs noun heads.

## Algorithm:

For every relation category-parent:

1. Find possible Cyc terms for category.
2. Find possible Cyc terms for parent category.
3. If any Cyc terms for category is in relation genls to Cyc term for parent category, then it is semantic relation. 

# Future

Use another taxonomy, e.g. WordNet.

# Removing cycles

Analyzing only semantic parents there are 16 cycles, that was resolved manually:
```ruby
["Educational organizations", "Educational institutions"]
["American Calvinist and Reformed Christians", "American Calvinist and Reformed Christians by denomination"]
["Non-profit organizations", "Community-building organizations", "Community-based organizations", "Non-profit organizations by type"]
["Landforms by country", "International landforms"]
["Bulgarian people", "Ethnic Bulgarian people"]
["Data-centric programming languages", "Persistent programming languages"]
["0-6-0 locomotives", "C locomotives"] # Locomotives of the C wheel arrangement in UIC classification and AAR classification. This is equivalent to 0-6-0 in Whyte notation.
["Agrarian politics", "Food politics"]
["Tropical flora", "Pantropical flora"]
["Bangladeshi Nobel laureates", "Bengali Nobel laureates"]
["Arcade Comics", "Awesome Comics"] # rozne studia
["15th-century Byzantine people", "15th-century Greek people"]
["Catalans Dragons players", "AS Saint Estève players"]
["Musician video games", "Band-centric video games"]
["Protected areas of Hawaii (island)", "Protected areas of Hawaii County, Hawaii"]
["Marius songs", "Songs written by Marius"]
```

> Can't make table with lists.

We present category with parents, parent causing cycle with parents and decision.

**Non-profit organizations**
- Categories requiring diffusion
- Categories which are included in the JEL classification codes
- Commons category with local link same as on Wikidata
- Community-building organizations
- Organizations by legal status
- Social economy

**Community-building organizations**
- Community-based organizations
- Community building
- Community organizing
- Non-profit organizations

**Decision:** Non-profit organization is subcategory to Community-building organizations.

---