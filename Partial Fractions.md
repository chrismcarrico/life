> In algebra, the partial fraction decomposition or partial fraction expansion of a rational fraction (that is, a fraction such that the numerator and the denominator are both polynomials) is an operation that consists of expressing the fraction as a sum of a polynomial (possibly zero) and one or several fractions with a simpler denominator.
>
> The importance of the partial fraction decomposition lies in the fact that it provides algorithms for various computations with rational functions, including the explicit computation of antiderivatives, Taylor series expansions, inverse Z-transforms, and inverse Laplace transforms.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Partial_fraction_decomposition)

## Equations

Distinct linear factors:

$$
\frac{P(s)}{(s-a)(s-b)} = \frac{A}{s-a} + \frac{B}{s-b}
$$

**Heaviside cover-up method**: $A = \left.\dfrac{P(s)}{s-b}\right|_{s=a}$, i.e. cover up the $(s-a)$ factor and substitute $s=a$.

Repeated factor $(s-a)^2$: use $\frac{A}{s-a}+\frac{B}{(s-a)^2}$. Irreducible quadratic: use $\frac{As+B}{s^2+\omega^2}$, which inverts to $\cos$ and $\sin$.

**Examples** (SPCE 5005):

- hw7, #3 — $Y_1 = \dfrac{3s+22}{(s+5)(s-2)}$. Cover-up: at $s=2$, $A = 28/7 = 4$; at $s=-5$, $B = 7/(-7) = -1$. So $Y_1=\dfrac{4}{s-2}-\dfrac{1}{s+5}$ and $y_1=4e^{2t}-e^{-5t}$.
- exam2, #1 — $Y_1=\dfrac{160(s+0.16)}{(s+0.062)(s+0.258)}$. Cover-up: at $s=-0.062$, $A=160(0.098)/0.196=80$; at $s=-0.258$, $B=160(-0.098)/(-0.196)=80$. So $y_1=80e^{-0.062t}+80e^{-0.258t}$. See [[Laplace Transform]].

Related: [[Laplace Transform]], [[SPCE 5005]]
