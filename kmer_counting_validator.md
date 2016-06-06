Counting k-mers Validator (Counting k-mers)
===================

Description
-----------

Validates output of benchmarks in the counting k-mers category.

Output
-------

Will output `1` on stdout if all numbers in the file-output of the benchmark and
the reference output matches. If anything is missing, it will return `0`.

Example
-------

For simplicity, we omit the ≥ 5 match rule.

The reference output:

```
0: 2
1: 3
2: 1
3: 1
4: 1
5: 1
6: 3
```

The output of the benchmark:

```
0: 2
  1: 3
6: 3
2: 1
3  :   1


4: 1
5: 1
```

As you can see, the validator accepts reordering in the lines and additional
whitespaces.
