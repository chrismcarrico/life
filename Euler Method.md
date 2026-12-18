> In mathematics and computational science, the Euler method (also called the forward Euler method) is a first-order numerical procedure for solving ordinary differential equations (ODEs) with a given initial value. It is the most basic explicit method for numerical integration of ordinary differential equations and is the simplest Runge–Kutta method.
>
> The Euler method is a first-order method, which means that the local error (error per step) is proportional to the square of the step size, and the global error (error at a given time) is proportional to the step size.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Euler_method)

## Equations

For $y'=f(x,y)$, $y(x_0)=y_0$, step size $h$:

$$
y_{n+1} = y_n + h\,f(x_n, y_n), \qquad x_{n+1}=x_n+h
$$

Global error is $O(h)$: halving $h$ roughly halves the error.

**Example** (SPCE 5005, hw9, Problem 9) — $y'=xy^2$, $y(0)=1$, $h=0.1$, on $[0,1]$. The exact solution is $y=\dfrac{2}{2-x^2}$, so $y(1)=2$.
The first steps are $y_1=1+0.1(0)(1)=1$ and $y_2=1+0.1(0.1)(1)^2=1.01$. At $x=1$: $y\approx1.7129$, an error of **0.287**.

See the comparison table in [[Runge–Kutta Methods]].

Related: [[Heun's Method]], [[Slope Field]], [[SPCE 5005]]
