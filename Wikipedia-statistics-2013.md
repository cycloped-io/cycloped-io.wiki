## Number of articles

Rod query:

```ruby
Concept.count
Redirect.count
Category.count
```

| article type | count |
|--------------|-------|
| regular article | 4237308 |
| redirect | 6107677 |
| category | 1062752 |
| disambiguation page | ? |
| template | ? |

## Number of categories per article

```ruby
histogram = Concept.inject(Hash.new(0)){|h,c| h[c.categories.count] += 1; h }
```

### Mean = 3.96

```ruby
histogram.inject(0){|s,(k,v)| s + k * v } / Concept.count.to_f
```

### Median = 3

```ruby
histogram.sort_by{|k,v| k }.inject(0){|s,(k,v)| break k if(s + v > Concept.count / 2); s + v}
```

### Histogram

```ruby
histogram.sort{|(k1,v1),(k2,v2)| v1 == v2 ? k1 <=> k2 : v2 <=> v1 }.
  select{|k,v| v > 10 }.each{|k,v| puts "| #{k} | #{v} |"}
```

(limited to article count > 10)

| categories count | article count |
|------------------|---------------|
| **1** | **863259** |
| 2 | 753383 |
| 3 | 615969 |
| 4 | 463224 |
| 5 | 354215 |
| 6 | 260335 |
| **0** | **197990** |
| 7 | 190159 |
| 8 | 138280 |
| 9 | 100514 |
| 10 | 73093 |
| 11 | 53056 |
| 12 | 39712 |
| 13 | 30225 |
| 14 | 22679 |
| 15 | 17366 |
| 16 | 13508 |
| 17 | 10401 |
| 18 | 8336 |
| 19 | 6500 |
| 20 | 5097 |
| 21 | 3947 |
| 22 | 3197 |
| 23 | 2475 |
| 24 | 1892 |
| 25 | 1516 |
| 26 | 1250 |
| 27 | 1046 |
| 28 | 754 |
| 29 | 595 |
| 30 | 473 |
| 31 | 437 |
| 32 | 335 |
| 33 | 278 |
| 34 | 238 |
| 35 | 187 |
| 36 | 139 |
| 37 | 128 |
| 38 | 113 |
| 39 | 101 |
| 41 | 76 |
| 42 | 66 |
| 40 | 60 |
| 43 | 46 |
| 45 | 45 |
| 47 | 43 |
| 46 | 35 |
| 44 | 34 |
| 48 | 24 |
| 52 | 24 |
| 49 | 20 |
| 50 | 20 |
| 51 | 19 |
| 56 | 14 |
| 54 | 13 |
| 53 | 12 |
| 58 | 12 |
| 61 | 12 |
| 57 | 11 |

**Remarks**: 
* there are 863259 + 197990 = 1061249 articles with less than 2 categories. This is almost a 
  quarter of the number of articles.