## printrevcomb

Write a program that prints all unique combinations of three **different** digits in **descending order** on a single line, where the first digit is greater than the second and the second is greater than the third. Combinations are separated by `, `.

### Usage

```
$ go run . | cat -e
987, 986, 985, 984, 983, 982, 981, 980, 976, ..., 310, 210$
```

> `999` is invalid (digits not different). `789` is invalid (first digit is not the greatest).