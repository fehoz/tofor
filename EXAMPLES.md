# tofor examples

Worked examples for tofor: each one shows a small input with a unused trace problem and the exact report it produces.

## Example 1

```
$ tofor sample1.txt
tofor: variable 1: warn (unused trace)
```

Exit status: 1.

## Example 2

```
$ tofor sample2.txt
tofor: variable 2: ok (unused trace)
```

Exit status: 0.

## Example 3

```
$ tofor sample3.txt
tofor: variable 3: fix (unused trace)
```

Exit status: 1.

