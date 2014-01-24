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

**Decision:** Non-profit organization is subcategory to Community-building organizations, because the second is subcategory of Community-based organizations (which is subcategory of Organizations). So we delete relation: ("Community-based organizations", "Non-profit organizations by type").

---

**Landforms by country**
- Categories by country
- Commons category template with no category set
- Commons category with page title same as on Wikidata
- Container categories
- Geography by country
- International landforms
- Landforms by place

**International landforms**
- Landforms by country
- Landforms by place

**Decision:** Both have parent Landforms by place, so we delete relation in both directions.

---

**Bulgarian people**
- Bulgaria
- Commons category with local link same as on Wikidata
- Ethnic Bulgarian people
- Ethnic groups in the Balkans
- European people
- People by ethnicity
- People by nationality
- Slavic people by nationality

**Ethnic Bulgarian people**
- Bulgarian people
- People by ethnicity

**Decision:** Both have parent People by ethnicity, so we delete relation in both directions.

---

**Data-centric programming languages**
- Data management
- Persistent programming languages

**Persistent programming languages**
- Data-centric programming languages
- Database management systems
- Query languages

**Decision:** We delete (Persistent programming languages, Data-centric programming languages) because Persistent programming languages is subcategory of Query languages. 

---

**0-6-0 locomotives**
- C locomotives
- Commons category with local link same as on Wikidata
- Locomotives by wheel arrangement

**C locomotives**
- 0-6-0 locomotives
- Locomotives by wheel arrangement

**Decision:** Both have parent Locomotives by wheel arrangement, so we delete relation in both directions.

---

**Agrarian politics**
- Agrarianism
- Food politics
- Politics by issue
- Rural society

**Food politics**
- Agrarian politics
- Food and drink
- Malnutrition
- Politics by issue

**Decision:** Both have parent Politics by issue, so we delete relation in both directions.

---
