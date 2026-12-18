> In probability theory, a probability density function (PDF), density function, or density of an absolutely continuous random variable, is a function whose value at any given sample (or point) in the sample space (the set of possible values taken by the random variable) can be interpreted as providing a relative likelihood that the value of the random variable would be equal to that sample. Probability density is the probability per unit length; the probability of the random variable falling within a range of values is given by the integral of the density over that range.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Probability_density_function)

## Equations

$$
\int_{-\infty}^{\infty} f(x)\,dx = 1, \qquad P(a<X\le b)=\int_a^b f(x)\,dx
$$

Mean and variance:

$$
\mu = E[X] = \int x f(x)\,dx, \qquad \sigma^2 = E[X^2] - \mu^2
$$

**Examples** (SPCE 5005):

- hw10, 24.6 #1 — $f(x)=kx$ on $[0,2]$.
  - Normalise: $\int_0^2 kx\,dx = 2k = 1$, so $k=\tfrac12$.
  - $\mu = \int_0^2 \tfrac12x^2\,dx = \tfrac43$.
  - $E[X^2]=\int_0^2\tfrac12x^3\,dx=2$, so $\sigma^2 = 2-\tfrac{16}{9}=\tfrac29$.
- exam2, #6 — $f(x)=ke^{-x}$ on $[0,2]$. Normalise: $k(1-e^{-2})=1$, so $k=\dfrac{e^2}{e^2-1}$. Then $P(X\ge1)=k(e^{-1}-e^{-2})=\dfrac{e-1}{e^2-1}=\dfrac{1}{e+1}\approx0.2689$.

Related: [[Classical Probability]], [[Confidence Interval]], [[SPCE 5005]]
