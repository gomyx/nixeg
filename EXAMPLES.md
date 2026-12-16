# nixeg examples

Worked examples for nixeg: each one shows a small input with a sni check problem and the exact report it produces.

## Example 1

```
$ nixeg sample1.txt
nixeg: certificate 1: fix (sni check)
```

Exit status: 1.

## Example 2

```
$ nixeg sample2.txt
nixeg: certificate 2: ok (sni check)
```

Exit status: 0.

## Example 3

```
$ nixeg sample3.txt
nixeg: certificate 3: ok (sni check)
```

Exit status: 0.

