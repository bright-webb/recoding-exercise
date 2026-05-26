# fishandchips


## Instructions

Create a function:

```go
func FishAndChips(arr []string) []string
```

The function should return a new slice containing only the strings that contain either:

- "fish"
- "chips"

The order of the elements must be preserved.

## Example

```go
input := []string{
    "burger",
    "fish pie",
    "chips deluxe",
    "pizza",
}

fmt.Println(FishAndChips(input))
```

## Output

```text
[fish pie chips deluxe]
```

## Requirements

- Preserve the original order.
- Return an empty slice if no matches are found.
- Do not modify the original slice.

## Expected Function

```go
func FishAndChips(arr []string) []string
```