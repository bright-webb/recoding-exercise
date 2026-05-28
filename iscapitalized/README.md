## IsCapitalized

Write a function that returns `true` if every word in the string begins with an uppercase letter or a non-alphabetic character.

- Returns `false` if any word begins with a lowercase letter.
- Returns `false` if the string is empty.

### Expected Function

```go
func IsCapitalized(s string) bool
```

### Usage

```go
fmt.Println(IsCapitalized("Hello! How are you?")) // false
fmt.Println(IsCapitalized("Hello How Are You"))   // true
fmt.Println(IsCapitalized("Whats 4this 100K?"))   // true
fmt.Println(IsCapitalized(""))                    // false
```
