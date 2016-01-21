### Time

> An important reason for considering time, is such that we don't ask the computer to do things faster than it is able.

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
3.0  # 3 bits required
>>> math.log(16, 2)
4.0
>>> math.log(32, 2)
5.0
```

- [Binary Logarithm on Wikipedia](https://en.wikipedia.org/wiki/Binary_logarithm)

<br>
<br>
<br>

### Thoughts

Interesting observations of things to try differently.

1. Continuous time
2. A decrementing program counter

#### Continuous Time

The Von Neumann computer architecture assumes that, even though time is continuous in the physical realm, time within a computer is discrete. It is either at time 1, or time 2, or time 3. Time does not progress inbetween these steps.

```
     ____      ____
    |    |    |    |
____|    |____|    |____
```

The reasoning being, that it is easier to think about a series of operations occurring at the same time within a single time step, as opposed to managing unrelated tasks. To me it sounds like a similar challenge involved in multi-threading and managing tasks you have no direct control over within any given frame of reference.

My question is, seeing as we have already "hit the bottom" of this exploration - or hit the limitation of this approach - could be benefit from a computer where time was continuous? What would change? Can it even be done? Physics certainly allows it. Electricity is continuous, much like time, but would our currently thinking model, or executing one line of code after another, be able to stretch to encompass such a change? If not, what alternative is there, what does it look like? Is the end result more or less efficiency? Efficiency in humans and conveying meaning into code, and/or efficiency in terms of wall-clock time?

**Update**

By coincidence, I stumbled upon the concept of `FPGA`, for "Field-Programmable Gate Array" which just so happens treats time as a continuous stream. Or rather, it doesn't involve a clock or sequential logic, but rather is a flow of pure electricity that you can program using logic gates. Wow!

My first thought is to implement Hack using this concept and I might do just that once I finish the course and have a holistic view on how it could actually be done.

#### Decrementing Counter

Another assumption made (only in the Von Neumann architecture?) is that of a program counter only allowing a series of instructions to be read and executed in a single direction. Forwards. Down. Next. Or what have you.

Simply thinking about what it would mean to execute the below code in the reverse direction doesn't seem to make a lot of sense.

```python
a = 5
b = a + 5
```

But that may be due to how we've managed to mend our mind to fit within this forwards way of thinking. It is certainly possible, even with pure software, to devise a programming language that facilitated evaluating lines of code in both directions, but is there any gain to it? What obstacles would we lift, and which are added?