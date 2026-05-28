## hiddenp

Write a **program** that checks if string `s1` is *hidden* inside string `s2`. `s1` is hidden in `s2` if every character of `s1` can be found in `s2` in the same order (not necessarily consecutively).

- Prints `1` if `s1` is hidden in `s2`, otherwise `0`, followed by a newline.
- An empty `s1` is always considered hidden.
- Prints nothing if the argument count is not exactly 2.

### Usage

```
$ go run . "fgex.;" "tyf34gdgf;'ektufjhgdgex.;.;rtjynur6" | cat -e
1$
$ go run . "abc" "2altrb53c.sse" | cat -e
1$
$ go run . "abc" "btarc" | cat -e
0$
$ go run . "DD" "DABC" | cat -e
0$
$ go run .
$
```