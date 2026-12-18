> In mathematics and computational science, Heun's method may refer to the improved or modified Euler's method (that is, the explicit trapezoidal rule), or a similar two-stage Runge–Kutta method. It is named after Karl Heun and is a numerical procedure for solving ordinary differential equations (ODEs) with a given initial value. Both variants can be seen as extensions of the Euler method into two-stage second-order Runge–Kutta methods.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Heun%27s_method)

## Equations

Predictor–corrector (improved Euler):

$$
\begin{aligned}
k_1 &= h\,f(x_n, y_n) \\
y^* &= y_n + k_1 \quad\text{(Euler predictor)} \\
k_2 &= h\,f(x_{n+1}, y^*) \\
y_{n+1} &= y_n + \tfrac12(k_1 + k_2) \quad\text{(average of the two slopes)}
\end{aligned}
$$

Global error is $O(h^2)$.

**Examples** (SPCE 5005):

- hw9, Problem 7 — $y'=xy^2$, $y(0)=1$, $h=0.1$. The first step has $k_1=0$, $y^*=1$, $k_2=0.1(0.1)(1)^2=0.01$, so $y_1=1.005$ (the exact value is 1.005025). At $x=1$: $y\approx1.98813$, an error of **0.0119**, about 24× better than [[Euler Method|Euler]].
- exam2, #5 — $y'=3y$, $y(0)=2.7$, $h=0.1$; exact $y=2.7e^{3t}$ by [[Separation of Variables]] (see [[Exponential Decay]] for growth). Step 1: $k_1=0.81$, $k_2=0.3(3.51)=1.053$, $y_1=3.6315$.

| $t$ | Heun | Exact | Error | % Error |
|---|---|---|---|---|
| 0 | 2.7 | 2.7 | 0 | 0 |
| 0.1 | 3.63150 | 3.64462 | 0.01312 | 0.36% |
| 0.2 | 4.88437 | 4.91972 | 0.03535 | 0.72% |
| 0.3 | 6.56947 | 6.64093 | 0.07145 | 1.08% |

For $y'=\lambda y$ each Heun step multiplies by $1+\lambda h+\tfrac12(\lambda h)^2=1.345$ versus the exact $e^{0.3}=1.3499$, so the relative error compounds by about 0.36% per step.

> [!note] Homework mistake
> exam2 #5: step 3 was written $y_3=6.57045$; with $k_1=1.465305$ and $k_2=1.904897$ it's $4.88435+\tfrac12(3.370202)=6.56945$. The $t=0.3$ error is then 0.0715 (1.08%), not 0.0705 (1.06%). (Step 2 is 4.88437; 4.88435 was a small rounding.)

Related: [[Runge–Kutta Methods]], [[SPCE 5005]]
