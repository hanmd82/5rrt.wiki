### `Enumerator::Lazy`

Here is a simple enumerator
```
range = (1..10)
range.each { |a| puts a**2 }
```

- What if you don't want to precompute?
- What if the range is infinite?

```
range = (1..Float::INFINITY)
range.each{ |a| puts a**2 } # HERE BE DRAGONS!!
```

```
lazy_range = Enumerator::Lazy.new(range) { |yielder, val| yielder << val }
lazy_range = lazy_range.map{|a| a**2}

lazy_range.next
# => 1 
2.3.0 :057 > lazy_range.next
# => 4 
2.3.0 :058 > lazy_range.next
# => 9 
```