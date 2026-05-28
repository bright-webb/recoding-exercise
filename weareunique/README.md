## WeAreUnique

Write a function that takes two strings and returns the count of characters that appear in **only one** of the strings (no duplicates counted).

- Returns `0` if there are no unique characters.
- Returns `1` if both strings are empty.

### Expected Function

```go
func WeAreUnique(str1, str2 string) int
```

### Usage

```go
fmt.Println(WeAreUnique("foo", "boo")) // 2
fmt.Println(WeAreUnique("", ""))       // 1
fmt.Println(WeAreUnique("abc", "def")) // 6
```
