### `Array#sample`

Select 1 or more random elements from an array

```
arr = 1.upto(10).to_a

arr.sample
# => 5

# can also return an array of randomly sampled element
arr.sample(2)
# => [5, 9]
```