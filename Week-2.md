### Binary Addition

Once we have addition, subtraction is free thanks to two's complement.

Here's traditional addition, the one you know from school.

```
 1
  931
+ 153
-----
 1084
```

The addition involves a "carry" when the result of adding two numbers *overflows* the space available for storage. The overflow is passed on to the next computation, which in this case simply is 0.

Binary addition works in much the same way.

```
      1
  010001
+ 100001
--------
  110010
```

<br>
<br>
<br>

#### Half Adder

The *half adder* takes two numbers and adds them together, without taking into consideration any previous carry. This is great for calculating the first number, because the carry is always 0.

```bash
     0
  ????1?
+ ????0?
--------
      1
```

Here is the truth table for the Half Adder.

```
a b | sum carry
----|----------
0 0 |  0    0
0 1 |  1    0
1 0 |  1    0
1 1 |  0    1
```

When there are two outputs in a truth table, we can consider each in turn where the result of each the output.

```
a b | sum carry
----|----------
0 0 |  0    0
0 1 |  1    0 --> NOT(a) AND b
1 0 |  1    0 --> a AND NOT(b)
1 1 |  0    1 
```

That's the value of `sum`.

```
a b | sum carry
----|----------
0 0 |  0    0
0 1 |  1    0
1 0 |  1    0
1 1 |  0    1 --> a AND b 
```

And that's the value of `carry`.

If we take a closer look at the truth table for just `a`, `b` and `sum` we'll find a remarkable resemblance.

```
a b | sum
----|----
0 0 |  0 
0 1 |  1 
1 0 |  1 
1 1 |  0 
```

That's the same as `XOR` from above!

Which means we can replace that whole ugly formula, with `XOR`, resulting in.

```
XOR(a=a, b=b, out=sum)
AND(a=a, b=b, out=carry)
```

Now I mentioned that the Half Adder does *not* take into account the carry from previous addition, so it is in essence only half done.

<br>
<br>
<br>

#### Full Adder

The Full Adder takes into account a carry from a previous operation, closing the loop on any addition operation.

```
a b c | sum carry
------|----------
0 0 0 |  0    0
0 0 1 |  1    0
0 1 0 |  1    0
0 1 1 |  0    1
1 0 0 |  1    0
1 0 1 |  0    1
1 1 0 |  0    1
1 1 1 |  1    1
```

With three outputs, are calculations grow exponentially, but the same theory remains.

```
a b c | sum carry
------|----------
0 0 0 |  0    0
0 0 1 |  1    0 --> NOT(a) AND NOT(b) AND c
0 1 0 |  1    0 --> NOT(a) AND b AND NOT(c)
0 1 1 |  0    1
1 0 0 |  1    0 --> a AND NOT(b) AND NOT(c)
1 0 1 |  0    1
1 1 0 |  0    1
1 1 1 |  1    1 --> a AND b AND c
```

Which equates to the rather long..

```
sum = (NOT(a) AND NOT(b) AND c) OR (NOT(a) AND b AND NOT(c))
OR (a AND NOT(b) AND NOT(c)) OR (a AND b AND c)
```

And can be shortened to.

```
(a XOR b) XOR c
```