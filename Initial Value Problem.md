> In multivariable calculus, an initial value problem (IVP) is an ordinary differential equation together with an initial condition which specifies the value of the unknown function at a given point in the domain. Modeling a system in physics or other sciences frequently amounts to solving an initial value problem. In that context, the differential initial value is an equation which specifies how the system evolves with time given the initial conditions of the problem.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Initial_value_problem)

## Equations

First order: $y' = f(x,y)$, $y(x_0)=y_0$. Second order: two conditions, $y(x_0)=K_0$ and $y'(x_0)=K_1$.

Procedure: find the general solution, then substitute the initial conditions to solve for the constants $c_1, c_2,\dots$

**Examples** (SPCE 5005):

- hw3, #9 — $y'+4y=1.4$ has the general solution $y=ce^{-4x}+0.35$ (check: $-4ce^{-4x}+4ce^{-4x}+1.4=1.4$ ✓). With $y(0)=2$: $c=1.65$.
- hw4, #15 — $4y''+25y=0$ with $y(0)=3$, $y'(0)=-2.5$ gives $y=3\cos 2.5x-\sin 2.5x$.
- hw5, #11 — systems: $\mathbf{y}(0)=[-12,0]^T$ fixes $c_1=-4$, $c_2=4$. See [[Systems of Linear ODEs]].

Related: [[Separation of Variables]], [[Characteristic Equation]], [[Superposition Principle]], [[SPCE 5005]]
