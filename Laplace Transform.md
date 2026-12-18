> In mathematics, the Laplace transform, named after Pierre-Simon Laplace, is an integral transform that converts a function of a real variable (usually t, in the time domain) to a function of a complex variable s (in the complex-valued frequency domain, also known as s-domain, or s-plane).
>
> The transform is useful for converting differentiation and integration in the time domain into much easier multiplication and division in the Laplace domain. Thus, the Laplace transform has many applications in science and engineering, mostly as a tool for solving linear differential equations and dynamical systems by simplifying ordinary differential equations and integral equations into algebraic polynomial equations, and by simplifying convolution into multiplication.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Laplace_transform)

## Equations

$$
F(s) = \mathcal{L}\{f(t)\} = \int_0^\infty e^{-st} f(t)\,dt
$$

Standard pairs:

| $f(t)$ | $F(s)$ |
|---|---|
| $1$ | $1/s$ |
| $t^n$ | $n!/s^{n+1}$ |
| $e^{at}$ | $1/(s-a)$ |
| $\cos\omega t$ | $s/(s^2+\omega^2)$ |
| $\sin\omega t$ | $\omega/(s^2+\omega^2)$ |

Derivatives (the initial conditions are built in):

$$
\mathcal{L}\{y'\} = sY - y(0), \qquad \mathcal{L}\{y''\} = s^2Y - sy(0) - y'(0)
$$

Differentiating the transform: $\mathcal{L}\{t^n f(t)\} = (-1)^n F^{(n)}(s)$. For convolution, $\mathcal{L}\{f*g\}=FG$; see [[Convolution]].

**Procedure for an ODE or system**: transform, solve the algebraic equations for $Y$ (often with [[Cramer's Rule]]), split into [[Partial Fractions]], then invert using the table.

**Examples** (SPCE 5005):

- hw7, #9 — $\mathcal{L}\{\tfrac12t^2\sin\pi t\} = \tfrac12F''(s)$ with $F=\pi/(s^2+\pi^2)$, which gives $\dfrac{3\pi s^2-\pi^3}{(s^2+\pi^2)^3}$.
- hw7, #3 (system) — $y_1'=-y_1+4y_2$, $y_2'=3y_1-2y_2$, $y_1(0)=3$, $y_2(0)=4$. Transforming gives $(s+1)Y_1-4Y_2=3$ and $-3Y_1+(s+2)Y_2=4$, with $\det=(s+5)(s-2)$. Then $Y_1=\dfrac{3s+22}{(s+5)(s-2)}=\dfrac{4}{s-2}-\dfrac{1}{s+5}$, so $y_1=4e^{2t}-e^{-5t}$ and $y_2=3e^{2t}+e^{-5t}$.
- hw7, #16 (coupled springs, 2nd order) — $Y_1=\dfrac{s}{s^2+4}+\dfrac{1}{s^2+1}$ gives $y_1=\cos2t+\sin t$. See [[Harmonic Oscillator]].
- exam2, #1 (two-tank mixing, 100 gal each, 160 lb in tank 1) — $y_1'=-0.16y_1+0.06y_2$, $y_2'=0.16y_1-0.16y_2$, $y_1(0)=160$, $y_2(0)=0$. Transforming gives $(s+0.16)Y_1-0.06Y_2=160$ and $-0.16Y_1+(s+0.16)Y_2=0$. Then $Y_1=\dfrac{160(s+0.16)}{s^2+0.32s+0.016}$ and $Y_2=\dfrac{25.6}{s^2+0.32s+0.016}$, with roots $s=-0.16\pm0.04\sqrt6\approx-0.062,\,-0.258$. [[Partial Fractions]] give $y_1=80e^{-0.062t}+80e^{-0.258t}$ and $y_2=130.64\,(e^{-0.062t}-e^{-0.258t})$.

> [!note] Homework mistakes
> - exam2 #1: the second transformed equation was written $(s-\tfrac{16}{100})Y_2-\tfrac{16}{100}Y_1=0$; it's $(s+\tfrac{16}{100})$. The sign slip carried into the denominator $s^2-0.32s+0.016$ and was silently flipped back when factoring, so the final answer is right.
> - exam2 #1: the $y_2$ coefficient is $25.6/(0.08\sqrt6)\approx130.64$, not 130.612 (rounding the roots to 0.062 and 0.258 shrank the gap $0.196$ vs $0.19596$). The intermediate $y_2$ line also had $+$ where the boxed answer correctly has $-$.

Related: [[Systems of Linear ODEs]], [[Integration By Parts]], [[SPCE 5005]]
