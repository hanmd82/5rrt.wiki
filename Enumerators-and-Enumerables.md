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
lazy_range = lazy_range.map{ |a| a**2 }

lazy_range.next
# => 1 
lazy_range.next
# => 4 
lazy_range.next
# => 9 
```

### `Enumerable#detect`

Use the `detect` method to return the first item that evaluates as true

```
(1..10).map{ |a| a**2 }
# => [1, 4, 9, 16, 25, 36, 49, 64, 81, 100] 
(1..10).select{ |a| a%2 == 0 }
# => [2, 4, 6, 8, 10] 
(1..10).detect{ |a| a%2 == 0 }
# => 2 

(1..10).select{ |a| a%2 == 0 }

(1..10).detect{ |a| a%2 == 0 }
```

### `Enumerable#each_cons(n) vs Enumerable#each_slice(n)`

- Use `each_cons(n)` to return arrays with sliding windows of `n` consecutive elements - overlapping
- Use `each_slice(n)` to pick a slice of `n` elements - non-overlapping

```
(1..10).each_cons(3){ |arr| p arr }
# [1, 2, 3]
# [2, 3, 4]
# [3, 4, 5]
# [4, 5, 6]
# [5, 6, 7]
# [6, 7, 8]
# [7, 8, 9]
# [8, 9, 10]
 
(1..10).each_slice(3){ |arr| p arr }
# [1, 2, 3]
# [4, 5, 6]
# [7, 8, 9]
# [10]
```

- each internal array also takes in a block in the usual manner

```
(1..10).each_cons(3){ |arr| p arr.map{ |a| a**2 } }
# [1, 4, 9]
# [4, 9, 16]
# [9, 16, 25]
# [16, 25, 36]
# [25, 36, 49]
# [36, 49, 64]
# [49, 64, 81]
# [64, 81, 100]

(1..10).each_slice(3){ |arr| p arr.map{ |a| a**2 } }
# [1, 4, 9]
# [16, 25, 36]
# [49, 64, 81]
# [100]
```