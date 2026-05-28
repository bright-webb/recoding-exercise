## ZipString

Write a function that compresses a string by replacing each run of consecutive identical characters with the count followed by the character.

- Only Latin alphabet characters will be tested.

### Expected Function

```go
func ZipString(s string) string
```

### Usage

```go
fmt.Println(ZipString("YouuungFellllas"))
fmt.Println(ZipString("Thee quuick browwn fox juumps over the laaazy dog"))
fmt.Println(ZipString("Helloo Therre!"))
```

### Output

```
1Y1o3u1n1g1F1e4l1a1s
1T1h2e1 1q2u1i1c1k1 1b1r1o2w1n1 1f1o1x1 1j2u1m1p1s1 1o1v1e1r1 1t1h1e1 1l3a1z1y1 1d1o1g
1H1e2l2o1 1T1h1e2r1e1!
```