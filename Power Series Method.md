> In mathematics, the power series method is used to seek a power series solution to certain differential equations. The solution is assumed to be a power series with unknown coefficients; substituting it into the equation gives a recurrence relation for the coefficients.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Power_series_solution_of_differential_equations) (paraphrased)

## Equations

At an ordinary point $x=0$ (coefficients analytic there), try

$$
y=\sum_{m=0}^{\infty}a_mx^m,\qquad y'=\sum_{m=1}^{\infty}ma_mx^{m-1},\qquad y''=\sum_{m=2}^{\infty}m(m-1)a_mx^{m-2}
$$

**Procedure**: substitute, shift indices so every sum is in $x^m$, handle the low-$m$ terms separately, then set each coefficient to zero to get a recurrence. $a_0$ and $a_1$ stay free (the two constants of the general solution). Look for a pattern and match a known series, e.g. $e^{x}=\sum x^k/k!$.

If $x=0$ is a regular singular point, use the [[Frobenius Method]] instead.

**Example** (SPCE 5005, exam2, #2) — $y''-4xy'+(4x^2-2)y=0$.
- Coefficient of $x^m$: $(m+2)(m+1)a_{m+2}-(4m+2)a_m+4a_{m-2}=0$, so
  $$a_{m+2}=\frac{(4m+2)a_m-4a_{m-2}}{(m+2)(m+1)}$$
- $m=0$: $2a_2-2a_0=0\Rightarrow a_2=a_0$. $m=1$: $6a_3-6a_1=0\Rightarrow a_3=a_1$.
- Then $a_4=\tfrac{a_0}{2}$, $a_5=\tfrac{a_1}{2}$, $a_6=\tfrac{a_0}{6}$, $a_7=\tfrac{a_1}{6}$, $a_8=\tfrac{a_0}{24}$, $a_9=\tfrac{a_1}{24}$, so $a_{2k}=\tfrac{a_0}{k!}$ and $a_{2k+1}=\tfrac{a_1}{k!}$.
- $y=(a_0+a_1x)\sum_k\frac{(x^2)^k}{k!}=\mathbf{(a_0+a_1x)\,e^{x^2}}$.

Related: [[Frobenius Method]], [[Superposition Principle]], [[SPCE 5005]]
