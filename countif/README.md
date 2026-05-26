# countif

## Instructions

Create a function with the following signature:

```go
func CountIf(f func(string) bool, arr []string) int
```

The function should return the number of elements in `arr` that satisfy the condition defined by `f`.

## Example

```go
isUpper := func(s string) bool {
    return s == strings.ToUpper(s)
}

result := CountIf(isUpper, []string{"HELLO", "world", "GO"})
fmt.Println(result)
```

## Output

```text
2
```

## Requirements

- Return the number of matching elements.
- Do not modify the original slice.
- Return `0` if no elements match.

## Expected Function

```go
func CountIf(f func(string) bool, arr []string) int
```