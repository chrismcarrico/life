> In numerical integration, Simpson's rules are several approximations for definite integrals, named after Thomas Simpson (1710–1761). The most basic, Simpson's 1/3 rule, weights $f(a)$, $f\!\left(\tfrac{a+b}{2}\right)$ and $f(b)$ by $1, 4, 1$ times $\tfrac{b-a}{6}$, and it is exact for polynomials of degree 3 or less. The rules are closed Newton–Cotes formulas.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Simpson%27s_rule) (paraphrased)

## Equations

Composite rule: split $[a,b]$ into an **even** number $2m$ of strips, $h=(b-a)/2m$, $f_j=f(a+jh)$:

$$
\int_a^b f(x)\,dx \approx \frac{h}{3}\Big(s_0 + 4s_1 + 2s_2\Big)
$$

$$
s_0 = f_0 + f_{2m}, \qquad s_1 = f_1+f_3+\dots+f_{2m-1}, \qquad s_2 = f_2+f_4+\dots+f_{2m-2}
$$

Error is $O(h^4)$: halving $h$ cuts the error by about 16.

**Example** (SPCE 5005, exam2, #7) — $I=\int_0^{0.4} x\,e^{-x^2}\,dx$ with $2m=10$, so $h=0.04$.

| $j$ | $x_j$ | $f_j$ |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0.04 | 0.03993605 |
| 2 | 0.08 | 0.07948963 |
| 3 | 0.12 | 0.11828438 |
| 4 | 0.16 | 0.15595598 |
| 5 | 0.20 | 0.19215789 |
| 6 | 0.24 | 0.22656660 |
| 7 | 0.28 | 0.25888646 |
| 8 | 0.32 | 0.28885389 |
| 9 | 0.36 | 0.31624083 |
| 10 | 0.40 | 0.34085752 |

- $s_0=0.34085752$, $s_1=0.92550561$, $s_2=0.75086611$.
- $I\approx\tfrac{0.04}{3}(0.34085752+4\cdot0.92550561+2\cdot0.75086611)=\mathbf{0.07392816}$.
- Exact, with $u=-x^2$, $x\,dx=-\tfrac12du$: $I=-\tfrac12\left[e^{u}\right]_0^{-0.16}=\tfrac12(1-e^{-0.16})=0.07392811$.
- Relative error $\approx7.7\times10^{-7}$ (0.000077%).

> [!note] Homework mistakes
> - $s_0=f_0+f_{10}$ was written as 0.03993605 (that's $f_1$); it's 0.34085752. The final $I$ is still right.
> - $f_8$ was written 0.26885389; it's 0.28885389 ($s_2$ is right).
> - The relative error is $7.7\times10^{-7}$ = 0.000077%, not 0.00000008 / 0.000008%.

Related: [[Runge–Kutta Methods]], [[Integration By Parts]], [[SPCE 5005]]
