These statistics are computed for the data extracted from the [Wikipedia SQL dumps](wikipedia-dumps).

## Number of articles

Rod query:

```ruby
Concept.count
Redirect.count
Category.count
```

| article type | count |
|--------------|-------|
| regular article | 4366636 |
| redirect | 6209480 |
| category | 1062632 |
| disambiguation page | ? |
| template | ? |

## Number of categories per article

```ruby
histogram = Concept.inject(Hash.new(0)){|h,c| h[c.categories.count] += 1; h }
```

### Mean = 6.4

```ruby
histogram.inject(0){|s,(k,v)| s + k * v } / Concept.count.to_f
```

### Median = 5

```ruby
histogram.sort_by{|k,v| k }.inject(0){|s,(k,v)| break k if(s + v > Concept.count / 2); s + v}
```

### Samples

```ruby
Concept.inject([]){|s,c| break s if s.size == 5; s + (c.categories.count == 0 && rand < 0.1 ? [c] : []) }.
  each{|c| puts " * [#{c.name}](http://en.wikipedia.org/wiki/#{c.name.sub(" ","_")})"}
```

#### With 0 categories

 * [Government of Ghana](http://en.wikipedia.org/wiki/Government_of Ghana)
 * [Pyrenoid](http://en.wikipedia.org/wiki/Pyrenoid)
 * [Ileia](http://en.wikipedia.org/wiki/Ileia)
 * [Lakhnauti](http://en.wikipedia.org/wiki/Lakhnauti)
 * [Current United States Congress](http://en.wikipedia.org/wiki/Current_United States Congress)

**Remarks:** 
* 