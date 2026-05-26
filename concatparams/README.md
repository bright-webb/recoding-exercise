# concatparams

## Objective

Learn how to manipulate slices of strings.

## Instructions

Create a function:

```go
func ConcatParams(args []string) string
```

The function should concatenate all elements of the slice into a single string.

Each element must be separated by a newline character (`\n`).

## Example

```go
args := []string{
    "hello",
    "world",
    "golang",
}

fmt.Print(ConcatParams(args))
```

## Output

```text
hello
world
golang
```

## Requirements

- Separate each element with a newline.
- Do not add an extra newline at the end.
- Return an empty string if the slice is empty.

## Expected Function

```go
func ConcatParams(args []string) string
```