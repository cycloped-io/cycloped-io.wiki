## Global support

We consider several strategies for the mapping using global heuristics. The primary goal is to assign
consistent mapping for a set of Categories in a given Wikipedia (sub-)taxonomy established via
semantic parent relationship. 

We plan to use:
* bottom-up strategy, where the evidence for a given mapping is accumulated from the leafs towards the roots
* top-down strategy, where the evidence for a given root is established via minimal number of 
  invalid (disambiguated) assignments of children (and all levels of grand-children)
* anchoring for categories with the highest relation support

## Global heuristics