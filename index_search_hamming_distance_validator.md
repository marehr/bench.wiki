Hamming distance validator (Indices)
===================

Description
-----------

Validates output of benchmarks in the indices category using the hamming
distance.

Output
-------

Will output `1` on stdout if all positions in the file-output of the benchmark
and the reference output matches. If anything is missing, it will return `0`.

Example
-------

The reference output:

```
30: 2545, 6788, 12546
40: 515375
518: 82537, 23370, 11545
```

The output of the benchmark:

```
40: 515375

 30: 12546, 2545, 6788

518 :23370,82537 ,  11545

```

As you can see, the validator accepts reordering in the lines, reordering within
a line and additional whitespaces.

It **doesn't** allow splitting of lines, e.g.
```
30: 12546
30: 2545, 6788
```
