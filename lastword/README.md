## LastWord

Write a function that returns the last word in a string followed by `\n`. A word is any sequence of characters delimited by spaces or the start/end of the string.

### Expected Function

```go
func LastWord(s string) string
```

### Usage

```go
fmt.Print(piscine.LastWord("this        ...       is sparta, then again, maybe    not"))
fmt.Print(piscine.LastWord(" lorem,ipsum "))
fmt.Print(piscine.LastWord(" "))
```

### Output

```
not
lorem,ipsum

```

---