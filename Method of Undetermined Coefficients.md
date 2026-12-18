> In mathematics, the method of undetermined coefficients is an approach to finding a particular solution to certain nonhomogeneous ordinary differential equations and recurrence relations. It is closely related to the annihilator method, but instead of using a particular kind of differential operator (the annihilator) in order to find the best possible form of the particular solution, an ansatz or 'guess' is made as to the appropriate form, which is then tested by differentiating the resulting equation. The method only works when the right-hand side is a polynomial, exponential, sine, cosine, or a finite sum or product of these.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Method_of_undetermined_coefficients)

## Equations

For $y''+ay'+by=r(x)$, guess $y_p$ from the form of $r(x)$:

| $r(x)$ | Guess for $y_p$ |
|---|---|
| $k e^{\gamma x}$ | $Ce^{\gamma x}$ |
| $k x^n$ | $K_nx^n+\dots+K_1x+K_0$ |
| $k\cos\omega x$ or $k\sin\omega x$ | $K\cos\omega x+M\sin\omega x$ |

**Modification rule**: if the guess is already a solution of the homogeneous equation, multiply it by $x$ (or by $x^2$ for a double root).

Substitute the guess, match coefficients, then $y=y_h+y_p$ ([[Superposition Principle]]).

**Examples** (SPCE 5005):

- Polynomial, hw4, #3 — $y''+3y'+2y=12x^2$. Guess $K_2x^2+K_1x+K_0$, match coefficients: $y=c_1e^{-x}+c_2e^{-2x}+6x^2-18x+21$.
- Trig, hw5, #9 — $y''+3y'+3.25y=3\cos t-1.5\sin t$. Match the $\cos$ and $\sin$ terms: $y_p=0.8\cos t+0.4\sin t$.
- Forced spring, exam1, #2 — $0.3y''+0.8y=\cos t-4\sin t$. With $y_p=a\cos t+b\sin t$: $0.5a=1$, $0.5b=-4$, so $y_p=2\cos t-8\sin t$. See [[Harmonic Oscillator]].

Related: [[Characteristic Equation]], [[SPCE 5005]]
