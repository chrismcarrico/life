> In mathematics, the characteristic equation (or auxiliary equation) is an algebraic equation of degree n upon which depends the solution of a given nth-order differential equation or difference equation. The characteristic equation can only be formed when the differential or difference equation is linear and homogeneous, and has constant coefficients.
>
> Solving the characteristic equation for its roots, r₁, ..., rₙ, allows one to find the general solution of the differential equation.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Characteristic_equation_(calculus))

## Equations

For $y'' + ay' + by = 0$, substituting $y=e^{\lambda x}$ gives

$$
\lambda^2 + a\lambda + b = 0, \qquad \lambda = \frac{-a \pm\sqrt{a^2-4b}}{2}
$$

| Case | Discriminant | General solution |
|---|---|---|
| I: distinct real roots | $a^2-4b>0$ | $y=c_1e^{\lambda_1x}+c_2e^{\lambda_2x}$ |
| II: real double root | $a^2-4b=0$ | $y=(c_1+c_2x)e^{-ax/2}$ |
| III: complex roots $-\tfrac a2\pm i\omega$ | $a^2-4b<0$ | $y=e^{-ax/2}(A\cos\omega x+B\sin\omega x)$ |

**Examples** (SPCE 5005):

- Case I, hw4, #3 — $y''+3y'+2y=0$: $\lambda=-1,-2$, so $y_h=c_1e^{-x}+c_2e^{-2x}$.
- Case II, hw4, #5 and #27 — $y''+2\pi y'+\pi^2y=0$: $\lambda=-\pi$ (double), so $y=(c_1+c_2x)e^{-\pi x}$. With $y(0)=4.5$, $y'(0)=-4.5\pi-1$: $y=(4.5-x)e^{-\pi x}$.
- Case III, hw5, #9 — $\lambda^2+3\lambda+3.25=0$: $\lambda=-1.5\pm i$, so $y_h=e^{-1.5t}(A\cos t+B\sin t)$.
- Pure imaginary, hw4, #15 — $4y''+25y=0$: $\lambda=\pm2.5i$, so $y=c_1\cos2.5x+c_2\sin2.5x$ (see [[Harmonic Oscillator]]).

> [!note] Homework mistake
> hw4 #5 and #27 wrote $e^{\pi x/2}$ and $e^{-\pi x/2}$. A double root $\lambda=-a/2$ with $a=2\pi$ gives $e^{-\pi x}$.

The same idea for systems is $\det(\mathbf{A}-\lambda\mathbf{I})=0$, see [[Eigenvalues and Eigenvectors]].

Related: [[Linear Independence]], [[Superposition Principle]], [[Method of Undetermined Coefficients]], [[SPCE 5005]]
