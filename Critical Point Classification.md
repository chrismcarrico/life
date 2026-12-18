> In mathematics, stability theory addresses the stability of solutions of differential equations and of trajectories of dynamical systems under small perturbations of initial conditions. For a planar linear system y′ = Ay, the origin is a critical point (equilibrium), and its type — node, saddle, center or spiral — and stability are determined by the eigenvalues of A, or equivalently by the trace and determinant of A.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Stability_theory)

## Equations

For $\mathbf{y}'=\mathbf{Ay}$ with a 2×2 matrix $\mathbf{A}$:

$$
p = \operatorname{tr}\mathbf{A} = \lambda_1+\lambda_2, \qquad q = \det\mathbf{A} = \lambda_1\lambda_2, \qquad \Delta = p^2-4q = (\lambda_1-\lambda_2)^2
$$

| Type | Condition | Eigenvalues |
|---|---|---|
| Node | $q>0$, $\Delta\ge0$ | real, same sign |
| Saddle point | $q<0$ | real, opposite signs |
| Center | $p=0$, $q>0$ | pure imaginary |
| Spiral point | $p\neq0$, $\Delta<0$ | complex, $\operatorname{Re}\neq0$ |

Stability: stable and attractive if $p<0$, $q>0$; stable if $p\le0$, $q>0$; unstable if $p>0$ or $q<0$.

**Example** (SPCE 5005, hw5, #9) — $\mathbf{A}=\begin{bmatrix}4&1\\4&4\end{bmatrix}$: $\lambda=6,2$, so $p=8$, $q=12$, $\Delta=16$. This is an **unstable node**: trajectories leave the origin. General solution: $y_1=c_1e^{6t}+c_2e^{2t}$, $y_2=2c_1e^{6t}-2c_2e^{2t}$.

Related: [[Systems of Linear ODEs]], [[Eigenvalues and Eigenvectors]], [[Slope Field]], [[SPCE 5005]]
