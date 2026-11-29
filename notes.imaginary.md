# Imaginary and Complex Numbers

## Table of contents

- [Imaginary and Complex Numbers](#imaginary-and-complex-numbers)
  - [Table of contents](#table-of-contents)
  - [1. Start with the imaginary unit](#1-start-with-the-imaginary-unit)
  - [2. Complex numbers](#2-complex-numbers)
  - [3. Purely imaginary numbers](#3-purely-imaginary-numbers)
  - [4. Real and imaginary parts](#4-real-and-imaginary-parts)
  - [5. The complex plane](#5-the-complex-plane)
  - [6. Modulus](#6-modulus)
  - [7. Argument and angle](#7-argument-and-angle)
  - [8. Polar form and Euler's formula](#8-polar-form-and-eulers-formula)
  - [9. Complex conjugate](#9-complex-conjugate)
  - [10. Arithmetic](#10-arithmetic)
  - [11. Complex functions](#11-complex-functions)
  - [12. Limits and analyticity](#12-limits-continuity-and-analyticity)
  - [13. Riemann Hypothesis terms](#13-terms-from-the-riemann-hypothesis)
  - [14. Important SymPy tools](#14-important-sympy-tools)
    - [Create real and complex symbols](#create-real-and-complex-symbols)
    - [Separate the components](#separate-the-components)
    - [Find the modulus and argument](#find-the-modulus-and-argument)
    - [Find the conjugate](#find-the-conjugate)
    - [Expand a complex expression](#expand-a-complex-expression)
    - [Simplify exactly](#simplify-exactly)
    - [Use Euler's formula](#use-eulers-formula)
    - [Convert to a numerical value](#convert-to-a-numerical-value)
    - [Evaluate the zeta function](#evaluate-the-zeta-function)
  - [15. SymPy and Python](#15-sympy-and-ordinary-python-two-forms-of-i)
  - [16. Common mistakes](#16-common-mistakes)
  - [17. One compact summary](#17-one-compact-summary)
  - [18. Analytic continuation](#18-analytic-continuation)
    - [Patching overlapping disks](#patching-overlapping-disks)

This guide explains the complex-number terms used in
[Riemann Hypothesis lessons 1-15](./riemann_hypothesis_lessons_1-15.md).
It assumes no previous knowledge of imaginary numbers.

## 1. Start with the imaginary unit

The imaginary unit $i$ is defined by

$$
i^2=-1.
$$

There is no real number whose square is $-1$. The symbol $i$ extends the
real numbers so that equations involving square roots of negative
numbers can be written.

For example:

$$
i^2=-1,\qquad i^3=-i,\qquad i^4=1.
$$

These powers repeat in a cycle of length four:

$$
1,\ i,\ -1,\ -i,\ 1,\ \ldots
$$

The number $i$ is not a numerical value on the real number line. It
defines a second direction, perpendicular to the real axis.

## 2. Complex numbers

A complex number has the form

$$
z=a+bi,
$$

where $a$ and $b$ are real numbers.

For example, in

$$
z=3+2i,
$$

- $a=3$ is the real part;
- $b=2$ is the imaginary part;
- $3+2i$ is the complete complex number.

The imaginary part is the real coefficient $2$, not $2i$.

The set of all complex numbers is written as $\mathbb{C}$. The set of
all real numbers is written as $\mathbb{R}$.

## 3. Purely imaginary numbers

A purely imaginary number has zero real part. It has the form

$$
z=bi,
$$

where $b$ is a real number.

Examples include $2i$, $-5i$, and $\tfrac12 i$.

If $b\ne0$, the number lies on the imaginary axis and is non-real. Some
authors include $0$ among purely imaginary numbers because $0=0i$; this
is a convention, since $0$ is also real.

It is important to distinguish these terms:

| Term | Meaning | Example |
| --- | --- | --- |
| Imaginary unit | The number $i$ with $i^2=-1$ | $i$ |
| Imaginary part | The coefficient of $i$ | $2$ in $3+2i$ |
| Purely imaginary | Real part is zero | $2i$ |
| Complex number | Real and imaginary parts | $3+2i$ |

Every real number is also a complex number:

$$
a=a+0i.
$$

## 4. Real and imaginary parts

For $z=a+bi$,

$$
\operatorname{Re}(z)=a
$$

and

$$
\operatorname{Im}(z)=b.
$$

For example:

$$
\operatorname{Re}(5-3i)=5,\qquad
\operatorname{Im}(5-3i)=-3.
$$

The sign belongs to the imaginary part. The imaginary part of $5-3i$ is
$-3$, not $3$.

## 5. The complex plane

A complex number is naturally drawn as a point:

$$
a+bi\longleftrightarrow(a,b).
$$

- The horizontal axis is the real axis.
- The vertical axis is the imaginary axis.
- The point $0$ is the origin.
- Purely imaginary numbers lie on the vertical axis.
- Real numbers lie on the horizontal axis.

Thus $3+2i$ is the same geometric point as $(3,2)$.

## 6. Modulus

The modulus is the distance of $z$ from the origin:

$$
|z|=\sqrt{a^2+b^2}.
$$

For $z=3+4i$,

$$
|3+4i|=\sqrt{3^2+4^2}=5.
$$

The modulus is always a non-negative real number. It is not the same as
the real part or imaginary part.

## 7. Argument and angle

The argument of $z$ is its angle from the positive real axis:

$$
\arg(z)=\theta.
$$

For $z=a+bi$, apart from the origin, the angle is determined by both
coordinates. The $\operatorname{atan2}$ function is often used because it
distinguishes quadrants:

$$
\theta=\operatorname{atan2}(b,a).
$$

The argument is not unique. Adding $2\pi$ radians, or $360^\circ$, gives
the same direction.

The principal argument is usually chosen in

$$
-\pi<\theta\leq\pi.
$$

The argument of $0$ is undefined.

## 8. Polar form and Euler's formula

Every nonzero complex number can be written in polar form:

$$
z=r(\cos\theta+i\sin\theta),
$$

where $r=|z|$ and $\theta=\arg(z)$.

Euler's formula states:

$$
e^{i\theta}=\cos\theta+i\sin\theta.
$$

Therefore a compact polar form is

$$
z=re^{i\theta}.
$$

In this form:

- multiplication multiplies moduli and adds angles;
- powers raise the modulus and multiply the angle;
- the connection between $i$ and rotation becomes visible.

For example:

$$
i=e^{i\pi/2}
$$

and

$$
i^2=e^{i\pi}=-1.
$$

## 9. Complex conjugate

The complex conjugate of $z=a+bi$ is

$$
\overline z=a-bi.
$$

It changes the sign of the imaginary part while keeping the real part
unchanged:

$$
\overline{3+4i}=3-4i.
$$

Geometrically, conjugation reflects a point across the real axis.

It also gives the useful identity

$$
z\overline z=|z|^2.
$$

## 10. Arithmetic

Addition and subtraction combine matching parts:

$$
(2+3i)+(4-i)=6+2i.
$$

Multiplication uses the ordinary distributive rule and $i^2=-1$:

$$
(2+3i)(4-i)=11+10i.
$$

Division is simplified by multiplying the numerator and denominator by
the conjugate:

$$
\frac{1}{2+i}
=\frac{1(2-i)}{(2+i)(2-i)}
=\frac{2-i}{5}.
$$

## 11. Complex functions

A complex function maps complex inputs to complex outputs:

$$
f:\mathbb{C}\to\mathbb{C}.
$$

If $z=x+iy$, then the output can be written

$$
f(z)=u+iv.
$$

Both the input and output have two real coordinates. A complete graph
therefore needs four real coordinates, so a common approach is to show:

- the input plane on the left;
- the output plane on the right;
- input points and their moved output points.

For $f(z)=z^2$:

$$
(x+iy)^2=(x^2-y^2)+2xy\,i.
$$

For a purely imaginary input $z=iy$,

$$
(iy)^2=-y^2.
$$

The result is real and non-positive.

## 12. Limits, continuity, and analyticity

A **limit** describes what $f(z)$ approaches as $z$ approaches a point.
In the complex plane, $z$ may approach from any direction, not merely
from the left or right.

A function is **continuous** at a point if nearby inputs produce nearby
outputs and the limit equals the function's value there.

A function is **complex differentiable** at a point if its complex
difference quotient has a limit there.

A function is **analytic** in a region if it is complex differentiable
throughout that region. Analytic functions have strong structural
properties and are central to the study of the Riemann zeta function.

## 13. Terms from the Riemann Hypothesis

A **zero** of a function is an input $z_0$ for which

$$
f(z_0)=0.
$$

The **trivial zeros** of the zeta function are

$$
-2,-4,-6,\ldots
$$

The **non-trivial zeros** lie in the **critical strip**:

$$
0<\operatorname{Re}(s)<1.
$$

The strip contains many complex numbers, because it fixes only the real
part between $0$ and $1$ and does not restrict the imaginary part.

The **critical line** is

$$
\operatorname{Re}(s)=\frac12.
$$

It contains numbers of the form

$$
s=\frac12+it,\qquad t\in\mathbb{R}.
$$

These are generally not purely imaginary: their real part is
$\frac12$. The term $it$ is purely imaginary, but the whole number
$\frac12+it$ is not.

The Riemann Hypothesis states that every non-trivial zero of $\zeta$
lies on this critical line.

## 14. Important SymPy tools

SymPy uses `sp.I` for the exact imaginary unit $i$.

```python
import sympy as sp

z = 3 + 4 * sp.I
```

### Create real and complex symbols

Assumptions tell SymPy what properties a symbol has:

```python
x, y = sp.symbols("x y", real=True)
w = sp.symbols("w", complex=True)
z = x + sp.I * y
```

The `real=True` assumptions are important. Without them, SymPy cannot
always know which part of an expression is real.

### Separate the components

```python
sp.re(z)             # x
sp.im(z)             # y
z.as_real_imag()      # (x, y)
```

For a numerical expression:

```python
z = 3 + 4 * sp.I

sp.re(z)             # 3
sp.im(z)             # 4
```

### Find the modulus and argument

```python
sp.Abs(z)            # 5
sp.arg(z)            # atan(4/3)
```

Use `sp.Abs` for symbolic mathematical expressions. In ordinary
Python, use `abs` for a concrete Python complex number.

### Find the conjugate

```python
sp.conjugate(3 + 4 * sp.I)   # 3 - 4*I
```

### Expand a complex expression

```python
sp.expand_complex((1 + sp.I)**2)   # 2*I
```

`expand_complex` exposes real and imaginary pieces. It is especially
useful when a symbol has real assumptions.

### Simplify exactly

```python
sp.simplify((1 + sp.I) * (1 - sp.I))   # 2
```

### Use Euler's formula

```python
sp.exp(sp.I * sp.pi / 2)             # I
sp.expand_complex(sp.exp(sp.I * x))  # I*sin(x) + cos(x)
```

`sp.expand_complex` on the last expression can also separate the
expression into cosine and sine terms when SymPy can use the relevant
assumptions.

### Convert to a numerical value

```python
value = sp.exp(sp.I * sp.pi / 4)
sp.N(value, 10)
```

`sp.N` evaluates a SymPy expression approximately. Keep an expression
symbolic while possible, then use `sp.N` when a decimal result is
needed.

### Evaluate the zeta function

```python
s = sp.Rational(1, 2) + sp.Float("14.134725") * sp.I
approximation = sp.N(sp.zeta(s), 15)
```

Use `sp.Rational(1, 2)` rather than Python's `1 / 2` when exactness
matters. Python's division creates a floating-point number first.

The familiar series for $\zeta(s)$ converges directly only when
$\operatorname{Re}(s)>1$. At the critical line, SymPy uses more general
methods to evaluate the analytically continued zeta function.

## 15. SymPy and ordinary Python: two forms of `i`

These are different but related:

```python
import sympy as sp

sympy_number = 3 + 4 * sp.I
python_number = 3 + 4j
```

Use `sp.I` for exact symbolic mathematics. Use `1j` for ordinary Python
numerical calculations, including NumPy arrays.

Python complex numbers have convenient properties:

```python
z = 3 + 4j

z.real       # 3.0
z.imag       # 4.0
abs(z)       # 5.0
z.conjugate()  # (3-4j)
```

In Python source code, `i` is normally an ordinary variable. The
imaginary-unit notation is `1j`, not `1i`.

## 16. Common mistakes

1. **Confusing a complex number with its imaginary part.**  
   The imaginary part of $3+2i$ is $2$, not $2i$.

2. **Calling every complex number imaginary.**  
   A complex number with a nonzero real part, such as $3+2i$, is neither
   real nor purely imaginary.

3. **Forgetting the sign.**  
   The imaginary part of $5-3i$ is $-3$.

4. **Confusing the critical line with the imaginary axis.**  
   The critical line has real part $\tfrac12$. The imaginary axis has
   real part $0$.

5. **Using a floating-point fraction too early.**  
   Use `sp.Rational(1, 2)` when the exact value is important.

6. **Expecting a finite numerical plot of both input and output.**  
   A complex function requires two real dimensions for its input and two
   more for its output.

## 17. One compact summary

For

$$
z=3+4i:
$$

| Idea | Value |
| --- | --- |
| Real part | $3$ |
| Imaginary part | $4$ |
| Conjugate | $3-4i$ |
| Modulus | $5$ |
| Point in the plane | $(3,4)$ |
| Argument | $\operatorname{atan2}(4,3)$ |
| Purely imaginary? | No |

## 18. Analytic continuation

### Patching overlapping disks

Suppose we start with the geometric series centered at $z_c=0$:

$$
f_1(z)=\sum_{n=0}^{\infty}z^n
=1+z+z^2+z^3+\cdots
$$

This series converges inside the open disk

$$
U_1=\{z\in\mathbb{C}:|z|<1\},
$$

of radius $1$ centered at $0$. Outside $|z|\ge1$—for example, at
$z=-\frac32$—the series $f_1(z)$ diverges.

1. **Choose an interior base point.**
   Pick $z_0=-\frac12$ inside $U_1$. Because $f_1$ is analytic at $z_0$,
   all derivatives match the underlying function

   $$
   f(z)=\frac{1}{1-z}.
   $$

2. **Form a new Taylor series at $z_0$.**
   Expand around $z_0=-\frac12$:

   $$
   f_2(z)=
   \sum_{n=0}^{\infty}
   \frac{f_1^{(n)}\!\left(-\frac12\right)}{n!}
   \left(z+\frac12\right)^n.
   $$

   The nearest singularity is at $z=1$, at distance

   $$
   \left|1-\left(-\frac12\right)\right|=\frac32.
   $$

   Thus $f_2(z)$ converges on the open disk

   $$
   U_2=
   \left\{
   z\in\mathbb{C}:
   \left|z+\frac12\right|<\frac32
   \right\}.
   $$

   This disk extends to $z=-2$, well outside $U_1$.

3. **Agree on the overlap $U_1\cap U_2$.**
   On the shared region, $f_1(z)$ and $f_2(z)$ give identical values.

4. **Evaluate outside $U_1$.**
   At $z=-\frac32$, which is inside $U_2$ but outside $U_1$,
   $f_2\!\left(-\frac32\right)$ converges to

   $$
   \frac{1}{1-(-3/2)}=\frac25=0.4.
   $$