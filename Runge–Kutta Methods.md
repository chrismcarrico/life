> In numerical analysis, the Runge–Kutta methods are a family of implicit and explicit iterative methods, which include the Euler method, used in temporal discretization for the approximate solutions of simultaneous nonlinear equations. These methods were developed around 1900 by the German mathematicians Carl Runge and Wilhelm Kutta.
>
> The most widely known member of the Runge–Kutta family is generally referred to as "RK4", the "classic Runge–Kutta method" or simply as "the Runge–Kutta method". RK4 is a fourth-order method, meaning that the local truncation error is on the order of O(h⁵), while the total accumulated error is on the order of O(h⁴).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods)

## Equations

Classical RK4:

$$
\begin{aligned}
k_1 &= h\,f(x_n,\ y_n) \\
k_2 &= h\,f(x_n+\tfrac h2,\ y_n+\tfrac{k_1}{2}) \\
k_3 &= h\,f(x_n+\tfrac h2,\ y_n+\tfrac{k_2}{2}) \\
k_4 &= h\,f(x_n+h,\ y_n+k_3) \\
y_{n+1} &= y_n + \tfrac16(k_1 + 2k_2 + 2k_3 + k_4)
\end{aligned}
$$

**Example** (SPCE 5005, hw9, Problem 11) — $y'=xy^2$, $y(0)=1$, $h=0.1$. First step: $k_1=0$, $k_2=0.005$, $k_3=0.005025$, $k_4=0.010101$, so $y_1=1.005025136$ (the exact value is 1.005025126).

### Method comparison at $x=1$ (exact $y=2$), hw9

| Method | Order | $y(1)$ | Error |
|---|---|---|---|
| [[Euler Method\|Euler]] | 1 | 1.712853 | $2.87\times10^{-1}$ |
| [[Heun's Method\|Improved Euler (Heun)]] | 2 | 1.988126 | $1.19\times10^{-2}$ |
| RK4 | 4 | 1.999991 | $8.80\times10^{-6}$ |

Each extra order buys orders of magnitude of accuracy for the same $h$. RK4 does 4 function evaluations per step to Euler's 1 and is still far cheaper for a given accuracy. The errors grow toward $x=1$ because the solution blows up at $x=\sqrt2$.

Related: [[Initial Value Problem]], [[SPCE 5005]]
