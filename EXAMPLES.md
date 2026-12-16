# xemoc-cname-flatten examples

Worked examples for xemoc-cname-flatten: each one shows a small input with a cname flatten problem and the exact report it produces.

## Example 1

```
$ xemoc-cname-flatten sample1.txt
xemoc-cname-flatten: record 1: fix (cname flatten)
```

Exit status: 1.

## Example 2

```
$ xemoc-cname-flatten sample2.txt
xemoc-cname-flatten: record 2: ok (cname flatten)
```

Exit status: 0.

## Example 3

```
$ xemoc-cname-flatten sample3.txt
xemoc-cname-flatten: record 3: warn (cname flatten)
```

Exit status: 1.

