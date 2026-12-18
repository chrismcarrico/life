> In mathematics, separation of variables (also known as the Fourier method) is any of several methods for solving ordinary and partial differential equations, in which algebra allows one to rewrite an equation so that each of two variables occurs on a different side of the equation.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Separation_of_variables)

## Equations

For $y' = f(x)\,g(y)$:

$$
\frac{dy}{g(y)} = f(x)\,dx \quad\Longrightarrow\quad \int \frac{dy}{g(y)} = \int f(x)\,dx + C
$$

**Examples** (SPCE 5005):

- hw3, #15 — $y'=-4x/y$, $y(2)=3$: $\int y\,dy=\int -4x\,dx$ gives $\tfrac12 y^2=-2x^2+C$, so $y^2+4x^2=25$ (an ellipse) and $y=\sqrt{25-4x^2}$.
- hw3, #19 — $y'=ky$ gives $\ln y = kt + C$, so $y=y_0e^{kt}$. See [[Exponential Decay]].
- hw4, #25 and exam1, #1 — [[Newton's Law of Cooling]].

Related: [[Initial Value Problem]], [[Slope Field]], [[SPCE 5005]]
