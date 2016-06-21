### `Array#sample`

Select 1 or more random elements from an array

```
arr = 1.upto(10).to_a

arr.sample
# => 5

# can also return an array of randomly sampled element
arr.sample(2)
# => [5, 9]

yoda_quotes = [
"Mind what you have learned Save you it can.",
"Wars not make one great.",
"You must unlearn what you have learned.",
"Named must your fear be before banish it you can.",
"Size matters not.",
]

yoda_quotes.sample
```