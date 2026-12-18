> In mathematics (in particular, functional analysis), convolution is a mathematical operation on two functions f and g that produces a third function f∗g, as the integral of the product of the two functions after one is reflected about the y-axis and shifted. The term convolution refers to both the resulting function and to the process of computing it.
>
> The convolution theorem states that under suitable conditions the Laplace (or Fourier) transform of a convolution is the pointwise product of the transforms.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Convolution)

## Equations

$$
(f*g)(t) = \int_0^t f(\tau)\,g(t-\tau)\,d\tau, \qquad \mathcal{L}\{f*g\} = F(s)\,G(s)
$$

Useful in reverse: if $H(s)=F(s)G(s)$ is hard to split into [[Partial Fractions]], then $h=f*g$.

**Example** (SPCE 5005, hw7, #7) — $t*e^t=\int_0^t\tau\,e^{t-\tau}d\tau=e^t\int_0^t\tau e^{-\tau}d\tau$. Using [[Integration By Parts]] this is $e^t-t-1$.
Check with transforms: $\tfrac{1}{s^2}\cdot\tfrac{1}{s-1}=\tfrac{1}{s-1}-\tfrac1s-\tfrac1{s^2}$, whose inverse is $e^t-1-t$ ✓.

Related: [[Laplace Transform]], [[SPCE 5005]]
