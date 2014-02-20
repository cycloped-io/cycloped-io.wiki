#### Wrong parse of prepositional phrase - same trees - generate at least 20k problems

University of Southern Maine **alumni** are good. 
```(ROOT
  (S
    (NP
      (NP (NNP University))
      (PP (IN of)
        (NP (NNP Southern) (NNP Maine) (NNS alumni))))
    (VP (VBP are)
      (ADJP (JJ good)))
    (. .)))
```

**Football** at the Summer Olympics are good.
```
(ROOT
  (S
    (NP
      (NP (NNP Football))
      (PP (IN at)
        (NP (DT the) (NNPS Summer) (NNPS Olympics))))
    (VP (VBP are)
      (ADJP (JJ good)))
    (. .)))
```

#### Use of pause (–) - 2k

Spain–Sweden **relations** are good.
```
(ROOT
  (NP
    (NP (NNP Spain))
    (: --)
    (S
      (NP (NNP Sweden) (NNS relations))
      (VP (VBP are)
        (ADJP (JJ good))))
    (. .)))
```

**vs** Spain-Sweden **relations** good.
```
(ROOT
  (S
    (NP (JJ Spain-Sweden) (NNS relations))
    (VP (VBP are)
      (ADJP (JJ good)))
    (. .)))
```