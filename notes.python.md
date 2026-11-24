# Python Notes: 

## What Sympy's `sp.series` does

`sp.series(expression, variable, center, order)` asks SymPy to expand an
expression as a power series near `center`.

For example:

```python
sp.series(1 / (1 - q), q, 0, 5)
```

Here:

- `1 / (1 - q)` is the expression.
- `q` is the symbolic variable to expand.
- `0` is the point around which to expand.
- `5` means keep powers below `q**5`: `1`, `q`, `q**2`, `q**3`,
  and `q**4`.

The result is:

$$
1 + q + q^2 + q^3 + q^4 + O(q^5)
$$

`O(q**5)` represents the omitted terms of order 5 and higher. The `0`
is the expansion point, not a starting value for `q`.

To keep only the first five terms, remove the remainder:

```python
finite_series = sp.series(1 / (1 - q), q, 0, 5).removeO()
```

## Substituting a prime expression

For a prime `p`, the Euler product has a factor
$\frac{1}{1 - p^{-s}}$. First expand using the temporary symbol `q`,
then substitute $p^{-s}$ for `q`:

```python
p = sp.Symbol("p", prime=True)
s = sp.Symbol("s", real=True)
q = sp.Symbol("q")

geom = sp.series(1 / (1 - q), q, 0, 5)
geom = geom.removeO().subs(q, p**(-s))
```

This gives the first five terms:

$$
1 + p^{-s} + p^{-2s} + p^{-3s} + p^{-4s}
$$

This is a finite expansion; the full geometric series continues with
higher powers of $p^{-s}$. It converges when $|p^{-s}| < 1$. For a prime
`p` and real $s > 0$, that condition holds.
