# sakow examples

Worked examples for sakow: each one shows a small input with a expiry warn problem and the exact report it produces.

## Example 1

```
$ sakow sample1.txt
sakow: certificate 1: ok (expiry warn)
```

Exit status: 0.

## Example 2

```
$ sakow sample2.txt
sakow: certificate 2: fix (expiry warn)
```

Exit status: 1.

## Example 3

```
$ sakow sample3.txt
sakow: certificate 3: fix (expiry warn)
```

Exit status: 1.

