> In calculus, and more generally in mathematical analysis, integration by parts or partial integration is a process that finds the integral of a product of functions in terms of the integral of the product of their derivative and antiderivative. It is frequently used to transform the antiderivative of a product of functions into an antiderivative for which a solution can be more easily found. The rule can be thought of as an integral version of the product rule of differentiation.
>
> The integration by parts formula states: ∫ u(x)v'(x) dx = u(x)v(x) − ∫ u'(x)v(x) dx, or more compactly, ∫ u dv = uv − ∫ v du. The former expression is written as a definite integral and the latter as an indefinite integral. Multiplying by du/dx dx converts the second integral into the form on the right.
>
> The integration by parts formula can also be viewed as an integral version of the product rule for derivatives, and it can be used to transform the integral of a product of functions into a form that is easier to compute. It corresponds to the rule for integration by substitution together with the fundamental theorem of calculus, and is essentially a generalization of the area interpretation of integration.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Integration_by_parts)

## Equations

$$
\int u\,dv = uv - \int v\,du
$$

Choose $u$ to be the factor that gets simpler when differentiated (LIATE: logs, inverse trig, algebraic, trig, exponential).

**Cyclic case**: if the original integral $I$ comes back after two applications, solve the equation for $I$.

**Examples** (SPCE 5005):

- hw3, #5 — $y'=4e^{-x}\cos x$. Apply integration by parts twice to $I=\int e^{-x}\cos x\,dx$, then solve for $I$:
  $I=\tfrac12 e^{-x}(\sin x-\cos x)$, so $y = 2e^{-x}(\sin x-\cos x) + C$.
- hw7, #7 — inside a [[Convolution]]: $t * e^t = e^t\int_0^t \tau e^{-\tau}\,d\tau$ with $u=\tau$, $dv=e^{-\tau}d\tau$:
  $= e^t\left[-\tau e^{-\tau}-e^{-\tau}\right]_0^t = e^t - t - 1$.

> [!note] Homework mistakes
> - hw3 #5 left out the $+C$.
> - hw7 #7: $-e^{-\tau}\big|_0^t = 1 - e^{-t}$, not $-e^{-t}-1$, so the boxed $-t-1-e^t$ should be $e^t-t-1$.

Related: [[Laplace Transform]], [[SPCE 5005]]
