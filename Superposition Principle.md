> The superposition principle, also known as superposition property, states that, for all linear systems, the net response caused by two or more stimuli is the sum of the responses that would have been caused by each stimulus individually. So that if input A produces response X, and input B produces response Y, then input (A + B) produces response (X + Y).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Superposition_principle)

## Equations

Homogeneous linear ODE: if $y_1, y_2$ are solutions, so is any $y = c_1y_1 + c_2y_2$. With a basis of [[Linear Independence|independent]] solutions, this is the general solution.

Nonhomogeneous: the general solution is the homogeneous solution plus one particular solution:

$$
y = y_h + y_p
$$

**Examples** (SPCE 5005):

- hw4, #15 — $y=c_1\cos2.5x+c_2\sin2.5x$; the [[Initial Value Problem|IVP]] $y(0)=3$, $y'(0)=-2.5$ gives $y=3\cos2.5x-\sin2.5x$.
- hw4, #3 — $y = \underbrace{c_1e^{-x}+c_2e^{-2x}}_{y_h} + \underbrace{6x^2-18x+21}_{y_p}$.
- Systems: $\mathbf{y}=c_1\mathbf{x}^{(1)}e^{\lambda_1t}+c_2\mathbf{x}^{(2)}e^{\lambda_2t}$, see [[Systems of Linear ODEs]].

Related: [[Method of Undetermined Coefficients]], [[SPCE 5005]]
