#### Function:
A sequence of instructions that maps an input to an output, made up of either single[^1], or totaled[^2] valued functions.


```ocaml
let square x = x * x
```


$f : ℤ → ℤ \text{ such that } x ↦ x \cdot x$
this function as $f$ from integers to integers such that $x$ maps to $x$ squared

`"Maps to"` is equivalent to writing
$f : x ↦x \cdot x$
$f : f(x) = x \cdot x$

> **Example:** define a function that returns *the sum of the squares* of two numbers
> ```ocaml
> let sum x y = x + y
> let square x = x * x
>
> let sum_of_two x y = sum (square x) (square y) 
> ```

#### Expressions:
Functional languages use expressions, and instructions are not commands or a concatenation of commands:
$\text{e.g. } \texttt{do\_thing\_1()| do\_thing\_2()|}$
but instead a composition of functions:
$\text{e.g. } \texttt{mul(add(2), add(3))|}$

[^1]: every input produces exactly one output
[^2]:the sum of a series of outputs or values,