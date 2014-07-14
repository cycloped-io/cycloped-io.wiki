We present category with parents, parent causing cycle with parents and decision how we resolved cycle. General rules are:
* if both categories have the same parent they are disconnected
* we do not want to make orphans 

# Rake

Cycles resolution is manual task.

### Run Cyc server

`opencyc/opencyc-4.0$ ./scripts/run-cyc.sh`

### Find semantic parents

`category-mapping$ rake semantic:parents`

### Find semantic cycles

`category-mapping$ rake semantic:cycles`

File `RLP_DATA_PATH/semantic_cycles.csv` is created with detected cycles paths.

### Cycles resolution

Every cycle needs manual resolution. It is needed to create file `RLP_DATA_PATH/resolve_cycles.csv` with child-parent relation and action (delete or add). Every row has 3 columns ([example file](https://github.com/structureddynamics/wikipedia-umbel/blob/master/category-mapping/data/resolve_cycles.csv)): action (DEL or ADD), child category name, parent category name.

Generate sample `resolve_cycles.csv` file with all relations deleted between first two categories in cycle. Also print parents of all categories in cycles.

`category-mapping$ rake semantic:resolve`

### Delete cycles

`category-mapping$ rake semantic:delete`

### Check cycles after deletion

`category-mapping$ rake semantic:check`

If there are cycles, the notification `Cycles exist!` is printed. If so you have to follow steps from "Cycles resolution".

### Load semantic parents to ROD

If there is no cycles, we can load semantic parents to ROD.

`category-mapping$ rake semantic:load`

### Load semantic children to ROD

Load semantic children using semantic parents for speed up.

`category-mapping$ rake semantic:children`

# Decisions

## The same parent - delete relation in both directions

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

**Decision:** Both have parent Landforms by place.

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

**Decision:** Both have parent People by ethnicity.

---

**0-6-0 locomotives**
- C locomotives
- Commons category with local link same as on Wikidata
- Locomotives by wheel arrangement

**C locomotives**
- 0-6-0 locomotives
- Locomotives by wheel arrangement

**Decision:** Both have parent Locomotives by wheel arrangement.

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

**Decision:** Both have parent Politics by issue.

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

**Decision:** Both have parent Comic book publishing companies of the United States.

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

**Decision:** Both have parent 15th-century people by nationality.

---

**Catalans Dragons players**
- AS Saint Estève players
- Catalans Dragons
- Rugby league players in France by club
- XIII Catalan players

**AS Saint Estève players**
- Catalans Dragons players
- Rugby league players in France by club

**Decision:** Both have parent Rugby league players in France by club.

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

**Decision:** Both have parent Geography of Hawaii (island).

---

**People in English history**
- English people
- English people by period

**English people by period**
- English people
- People in English history
- British people by period
- People by nationality and period


**Decision:** Both have parent English people.

---

**English people of Ugandan descent**
- People of Ugandan descent
- English people by ethnic or national origin
- English people of African descent
- British people of Ugandan descent

**British people of Ugandan descent**
- British people by ethnic or national origin
- People of Ugandan descent
- English people of Ugandan descent


**Decision:** Both have same parent People of Ugandan descent

---

**Catalans Dragons players**
- Rugby league players in France by club
- XIII Catalan players

**XIII Catalan players**
- Catalans Dragons players
- Rugby league players in France by club


**Decision:** Both have same parent Rugby league players in France by club


## Error - specialization

**Scholars by subject**
- Scholars
- Scholars and academics by subject

**Scholars and academics by subject**
- Scholars by subject
- Scholars and academics


**Decision:** We remove (Scholars and academics by subject, Scholars by subject) because of specialization.

---

**Footballers in England**
- Footballers in England by club
- Association footballers by country

**Footballers in England by club**
- Footballers in the United Kingdom by club
- Footballers who have played in England

**Footballers who have played in England**
- Footballers who have played in the United Kingdom
- Association footballers by country
- Footballers in England


**Decision:** We remove (Footballers in England, Footballers in England by club) because of specialization.

---

**House styles**
- Architectural styles
- American architectural styles

**American architectural styles**
- Architectural styles
- House styles


**Decision:** We remove (House styles, American architectural styles)
because of specialization.

---

**Minangkabau people**
- Indonesian people by ethnic or national origin
- People of Minangkabau descent
- Malaysian Minangkabau people

**Malaysian Minangkabau people**
- Malaysian people by ethnic or national origin
- Minangkabau people
- Malaysian people of Indonesian descent


**Decision:** We remove (Minangkabau people,Malaysian Minangkabau people) because of specialization.

---

**American Calvinist and Reformed Christians**
- Calvinist and Reformed Christians by nationality

**American Calvinist and Reformed Christians by denomination**
- American Calvinist and Reformed Christians


**Decision:** We remove (American Calvinist and Reformed Christians,American Calvinist and Reformed Christians by denomination) because of specialization.

---

**Schools in Fairfax County, Virginia**

**Classical schools in Fairfax County, Virginia**


**Decision:** We remove (Schools in Fairfax County, Virginia,Classical schools in Fairfax County, Virginia) because of specialization.

## Joint semantic intersection - delete relation in both directions

**Bangladeshi Nobel laureates**
- Bangladeshi people
- Bengali Nobel laureates
- Nobel laureates by nationality

**Bengali Nobel laureates**
- Bangladeshi Nobel laureates
- Indian Nobel laureates

**Decision:** Both removed.

---

**Marius songs**
- Songs written by Marius

**Songs written by Marius**
- Marius songs

**Decision:** Both removed and added both categories as child of Song writers by artist.

---

**People from Sicily**
- People of Sicilian descent
- People by region in Italy
- People by island in Italy

**People of Sicilian descent**
- Italian people
- People of Italian descent
- People from Sicily


**Decision:** Both removed.

---

**Office buildings in Washington, D.C.**
- Office buildings in the United States by city
- Office buildings in the United States by state
- Commercial buildings in Washington, D.C.

**Commercial buildings in Washington, D.C.**
- Office buildings in Washington, D.C.
- Commercial buildings in the United States by state


**Decision:** Both removed.

---

**Minangkabau people**
- Indonesian people by ethnic or national origin
- People of Minangkabau descent
- Malaysian Minangkabau people

**People of Minangkabau descent**
- People by ethnic or national descent
- Minangkabau people


**Decision:** Both removed.

---

**People of Swiss-German descent**
- People by ethnic or national descent
- People of Swiss descent
- Swiss-German people

**Swiss-German people**
- Swiss people by ethnic or national origin
- People of Swiss-German descent


**Decision:** Both removed.


## Rest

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

**Data-centric programming languages**
- Data management
- Persistent programming languages

**Persistent programming languages**
- Data-centric programming languages
- Database management systems
- Query languages

**Decision:** We delete (Persistent programming languages, Data-centric programming languages) because Persistent programming languages is subcategory of Query languages. 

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

**People from Rhode Island**
- People by state in the United States
- People from the Providence metropolitan area

**People from the Providence metropolitan area**
- People from Greater Boston
- People by metropolitan area in the United States
- People by populated place in Rhode Island

**People from Greater Boston**
- People by metropolitan area in the United States
- People by populated place in Rhode Island
- People by populated place in Massachusetts
- People by populated place in New Hampshire

**People by populated place in Rhode Island**
- People from Rhode Island
- People by populated place in the United States by state


**Decision:** Delete (People from the Providence metropolitan area,People from Greater Boston) and (People from Rhode Island,People from the Providence metropolitan area).

---

**Identity politics**
- Politics and race
- Cultural politics

**Politics and race**
- Politics by issue
- Identity politics


**Decision:** Both removed.

---

**Folk museums**
- History museums
- Ethnographic museums
- Museums by type
- Society museums

**Ethnographic museums**
- Anthropology museums
- Folk art museums and galleries
- Museums by type
- Society museums

**Folk art museums and galleries**
- Art museums and galleries
- Folk museums


**Decision:** We remove (Ethnographic museums, Folk art museums and galleries) because is wrong.

---

**Talent agents**
- Sports agents
- Literary agents
- Music people

**Literary agents**
- Talent agents
- People in literature
- People associated with books


**Decision:** Removed (Literary agents,Talent agents).

---

**Optical materials**
- Materials
- Transparent materials

**Transparent materials**
- Optical materials


**Decision:** We remove (Optical materials,Transparent materials)

---

**Polish symbols**
- National symbols of Poland

**National symbols of Poland**
- National symbols by nation
- Polish symbols


**Decision:** We remove (National symbols of Poland,Polish symbols)

---

**American people of Middle Eastern descent**
- American people by ethnic or national origin
- American people of Southwest Asian descent
- People of Middle Eastern descent

**American people of Southwest Asian descent**
- American people of Middle Eastern descent
- American people of Asian descent
- People of Southwest Asian descent


**Decision:** Both removed.

---

**People of Armenian descent**
- People by ethnic or national descent
- Ethnic Armenian people
- People of Southwest Asian descent
- People of Caucasian descent

**Ethnic Armenian people**
- People of Armenian descent
- People by ethnicity


**Decision:** We remove (Ethnic Armenian people,People of Armenian descent)

---

**People of the Tudor period**
- People in Welsh history
- 15th-century English people
- 16th-century English people
- 17th-century English people
- 15th-century Irish people
- 16th-century Irish people
- 17th-century Irish people
- 17th-century Welsh people
- 16th-century Welsh people
- 15th-century Welsh people
- English people by period

**16th-century English people**
- English people by century
- 16th-century people by nationality
- People of the Tudor period
- 16th-century European people


**Decision:** We remove (16th-century English people,People of the Tudor period)

---

**People of the Tudor period**
- People in Welsh history
- 15th-century English people
- 16th-century English people
- 17th-century English people
- 15th-century Irish people
- 16th-century Irish people
- 17th-century Irish people
- 17th-century Welsh people
- 16th-century Welsh people
- 15th-century Welsh people
- English people by period

**16th-century Welsh people**
- Welsh people by century
- People of the Tudor period
- 16th-century European people


**Decision:** We remove (16th-century Welsh people,People of the Tudor period)

---

**People from Wolverhampton**
- People by city or town in England
- People from Staffordshire (before 1974)
- People from Wolverhampton (district)
- People from the Black Country
- People educated at Wolverhampton Grammar School

**People educated at Wolverhampton Grammar School**
- People from Wolverhampton
- People educated by school in the West Midlands (county)


**Decision:** We remove (People from Wolverhampton,People educated at Wolverhampton Grammar School)

---

**High Holy Days**
- Jewish holy days
- Ten Days of Repentance

**Ten Days of Repentance**
- High Holy Days


**Decision:** We remove (High Holy Days,Ten Days of Repentance)