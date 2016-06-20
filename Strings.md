### `String#squeeze`

- reduces duplicate neighboring specified characters down to one in length
- when no params are provided, all duplicate neighboring characters (including whitespace) will be reduced

```
"Hello and    Welcome to RubySG meetup!".squeeze(" ")
# => "Hello and Welcome to RubySG meetup!"

"Hello and    Welcome to RubySG meetup!".squeeze
# => "Helo and Welcome to RubySG metup!"
```