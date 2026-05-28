## canjump

Given an array of non-negative integers where each value represents the **exact** number of steps you must take forward from that position, determine if it is possible to reach and stay at the last index starting from the first.

- Returns `true` if the last index is reachable without stepping out of bounds.
- Returns `true` if the input has only one element.
- Returns `false` if the array is empty.

### Expected Function

```go
func CanJump(nums []uint) bool
```

### Example

```
input := []uint{2, 3, 1, 1, 4}

Position: 0  1  2  3  4
Steps:    2  3  1  1  4
          ^
// From position 0, take 2 steps → land on position 2
// From position 2, take 1 step  → land on position 3
// From position 3, take 1 step  → land on position 4 (last index) ✓
```

### Usage

```go
package main

import (
    "fmt"
    "piscine"
)

func main() {
    fmt.Println(piscine.CanJump([]uint{2, 3, 1, 1, 4})) // true
    fmt.Println(piscine.CanJump([]uint{3, 2, 1, 0, 4})) // false
    fmt.Println(piscine.CanJump([]uint{0}))              // true
}
```

### Output

```
true
false
true
```
