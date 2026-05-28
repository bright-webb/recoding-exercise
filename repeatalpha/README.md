## RepeatAlpha

Write a function that repeats each alphabetical character by its position in the alphabet (`a` = 1 repeat, `b` = 2 repeats, `e` = 5 repeats, etc.). Non-alphabetic characters are left unchanged. Case is preserved.

### Expected Function

```go
func RepeatAlpha(s string) string
```

### Usage

```go
fmt.Println(piscine.RepeatAlpha("abc"))           // abbccc
fmt.Println(piscine.RepeatAlpha("Choumi."))        // CCccchhhhhhhhooooooooooooooouuuuuuuuuuuuuuuuuuuuummmmmmmmmmmmmiiiiiiiii.
fmt.Println(piscine.RepeatAlpha(""))               // (empty)
fmt.Println(piscine.RepeatAlpha("abacadaba 01!"))  // abbacccaddddabbba 01!
```