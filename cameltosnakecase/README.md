## CamelToSnakeCase

Write a function that converts a valid camelCase string to snake_case.

**Valid camelCase rules:**
- Does not end on an uppercase letter (e.g. `CamelCasE` is invalid).
- No two consecutive uppercase letters (e.g. `CamelCAse` is invalid).
- No numbers or punctuation anywhere (e.g. `camelCase1` is invalid).

If the string is empty or not valid camelCase, return it unchanged.

### Expected Function

```go
func CamelToSnakeCase(s string) string
```

### Usage

```go
fmt.Println(piscine.CamelToSnakeCase("CamelCase"))  // camel_case
fmt.Println(piscine.CamelToSnakeCase("camelCase"))  // camel_case
fmt.Println(piscine.CamelToSnakeCase("CamelCase1")) // CamelCase1
fmt.Println(piscine.CamelToSnakeCase("CamelCAse"))  // CamelCAse
```