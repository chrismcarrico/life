> In classical mechanics, a harmonic oscillator is a system that, when displaced from its equilibrium position, experiences a restoring force F proportional to the displacement x: F = −kx, where k is a positive constant. If F is the only force acting on the system, the system is called a simple harmonic oscillator, and it undergoes simple harmonic motion: sinusoidal oscillations about the equilibrium point, with a constant amplitude and a constant frequency.
>
> If a frictional (damping) force proportional to the velocity is also present, the oscillator is described as a damped oscillator. A driven (forced) oscillator has an external time-dependent force applied, and resonance occurs when the driving frequency approaches the natural frequency.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Harmonic_oscillator)

## Equations

$$
m y'' + c y' + k y = F(t), \qquad \omega_0 = \sqrt{k/m}
$$

- Undamped, free ($c=0$, $F=0$): $y=A\cos\omega_0t+B\sin\omega_0t$
- Damped: the three cases of the [[Characteristic Equation]] (overdamped, critically damped, underdamped)
- Forced: $y=y_h+y_p$, with $y_p$ from [[Method of Undetermined Coefficients]]

Coupled masses (Newton's 2nd law on each mass, with spring constant $k$):

$$
y_1'' = -ky_1 + k(y_2-y_1), \qquad y_2'' = -k(y_2-y_1) - ky_2
$$

**Examples** (SPCE 5005):

- exam1, #2 — $m=0.3$ kg, $k=0.8$ N/m, $F=\cos t-4\sin t$ N: $\omega_0=\sqrt{0.8/0.3}\approx1.633$ rad/s, so $y=A\cos1.633t+B\sin1.633t+2\cos t-8\sin t$. $A$ and $B$ come from the initial conditions.
- hw7, #16 — coupled springs with $k=4$ and forcing $\pm11\sin t$, solved with the [[Laplace Transform]]: $y_1=\cos2t+\sin t$, $y_2=\cos2t-\sin t$.

Related: [[Systems of Linear ODEs]], [[SPCE 5005]]
