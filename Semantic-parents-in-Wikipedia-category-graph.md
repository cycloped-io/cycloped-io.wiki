# Approach

Decision, if parent relation is semantic, is made on existence genls relation between theirs noun heads.

## Algorithm:

For every relation category-parent:

1. Find possible Cyc terms for category.
2. Find possible Cyc terms for parent category.
3. If any Cyc terms for category is in relation of generalization (genls) to Cyc term for parent category, then it is semantic relation. 

# Future

Use another taxonomy, e.g. WordNet.

# Removing cycles

Analyzing only semantic parents there are 39 cycles, that was resolved manually.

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

**Tropical flora**
- Pantropical flora
- Plants by habitat
- Tropics

**Pantropical flora**
- Flora by region
- Plants
- Tropical flora

**Decision:** Both removed.

---

**Bangladeshi Nobel laureates**
- Bangladeshi people
- Bengali Nobel laureates
- Nobel laureates by nationality

**Bengali Nobel laureates**
- Bangladeshi Nobel laureates
- Indian Nobel laureates

**Decision:** Both removed.

---

**Arcade Comics**
- Awesome Comics
- Comic book publishing companies of the United States
- Wikipedia categories named after media companies of the United States

**Awesome Comics**
- Arcade Comics
- Comic book publishing companies of the United States
- Defunct comics and manga publishing companies
- Wikipedia categories named after media companies of the United States

**Decision:** Both have parent Comic book publishing companies of the United States, so we delete relation in both directions.

---

**15th-century Byzantine people**
- 15th-century Christians
- 15th-century Greek people
- 15th-century people by nationality
- 15th century in the Byzantine Empire
- Byzantine people by century
- Roman people by century

**15th-century Greek people**
- 15th-century Byzantine people
- 15th-century people by nationality
- 15th century in Greece
- Greek people by century
- Underpopulated year categories

**Decision:** Both have parent 15th-century people by nationality, so we delete relation in both directions.

---

**Catalans Dragons players**
- AS Saint Estève players
- Catalans Dragons
- Rugby league players in France by club
- XIII Catalan players

**AS Saint Estève players**
- Catalans Dragons players
- Rugby league players in France by club

**Decision:** Both have parent Rugby league players in France by club, so we delete relation in both directions.

---

**Musician video games**
- Band-centric video games
- Video game music
- Video games by genre

**Band-centric video games**
- Musician video games
- Video game music

**Decision:**  Band-centric video games remains child of Musician video games.

---

**Protected areas of Hawaii (island)**
- Geography of Hawaii (island)
- Protected areas of Hawaii County, Hawaii
- Protected areas of Hawaii by island


**Protected areas of Hawaii County, Hawaii**
- Geography of Hawaii (island)
- Protected areas of Hawaii (island)
- Protected areas of Hawaii by county
- Visitor attractions in Hawaii County, Hawaii

**Decision:** Both removed.

---

**Marius songs**
- Songs written by Marius

**Songs written by Marius**
- Marius songs

**Decision:** Both removed and added bot categories as child of Song writers by artist.