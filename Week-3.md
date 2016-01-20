### Time

Time is continuous, but continuous time is difficult to consider when dealing with logic. If 1+1 equals 2, was the second 1 available when it was added to the first? It sounds similar to what I'd expect happen in threading with race conditions. In fact, perhaps threading is a consequence of not considering time when first building the computer. Now what we do is cram time into discrete time steps via threading.

In any case, time within a computer is not continuous. It is discrete; only happening at fixed intervals. Because the circuitry determines logic based on electricity, and electricity not only has a fixed speed but more importantly the circuitry has a fixed speed at which a charge can change from positive to negative. This *delay* means that when we think of a discrete time step..

```
     ____      ____
    |    |    |    |
____|    |____|    |____
```

We will have to consider the fact that the circuitry cannot actually change *state* instantaneously in this way. But rather induce a transition from one state to another.

```
     __       __
    |   \    |   \
___/    |___/    |___
```

Because of this, we cannot evaluate the current state until after the circuitry has stabilised which means that the *time* between each state is limited to how quickly a transition can happen.

Is this the ultimate determining factor in the "hertz" of a computer? Does overclocking a CPU actually mean narrowing the gap between final and transitional states?

<br>
<br>
<br>

### Combinatorial Logic and Sequential Logic

In combinatorial logic, the output is related only to the input at any given time. Whatever happened before is irrelevant. For example, 1+1 is always equal to 2, regardless of previous logic.

Sequential logic on the other hand depends on logic from a previous "time step".

<br>
<br>
<br>

### Flip-Flops

A flip-flop produces the value from a previous time step.

For example, if the input is 1 on the first cycle, the output is unknown. The next time, the input it 0, and the output is 1. The next time, the output is 0, regardless of what the current input is.

A **Register** then, is a flip-flop frozen in time. A Register works like a Flip-Flop, except it doesn't change it's value unless it's `load` bit is set. Once the `load` bit is set, the Register works just like a Flip-Flop, outputting it's currently held value and storing the input.

The Register is used for persistent storage. Or rather, "volatile" persistent storage, such as RAM. Storage that vanishes once voltage stops streaming through the circuitry.

#### Binary Logarithm

![image](https://cloud.githubusercontent.com/assets/2152766/12452077/8271caf2-bf84-11e5-91f6-eff765f9cc26.png)

To figure out how many bits of Register you need to store an n-bit number, you can use the "binary logarithm", or log2.

```python
>>> # binary_logarithm.py
>>> import math
>>> math.log(8, 2)  # 8-bit value, log2
3.0  # 5 bits
>>> math.log(16, 2)
4.0
>>> math.log(32, 2)
5.0
```

- [Binary Logarithm on Wikipedia](https://en.wikipedia.org/wiki/Binary_logarithm)