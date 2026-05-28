## SaveAndMiss

Write a function that moves through a string in chunks of size `num`, alternating between **saving** the first chunk and **skipping** the next, returning the saved characters.

- If `num` is `0` or negative, return the original string unchanged.

### Expected Function

```go
func SaveAndMiss(arg string, num int) string
```

### Usage

```go
fmt.Println(piscine.SaveAndMiss("123456789", 3))                  // "123789"
fmt.Println(piscine.SaveAndMiss("abcdefghijklmnopqrstuvwyz", 3))  // "abcghimnostuz"
fmt.Println(piscine.SaveAndMiss("", 3))                           // ""
fmt.Println(piscine.SaveAndMiss("hello you all ! ", 0))           // "hello you all ! "
```
