> In linear algebra, an eigenvector or characteristic vector is a (nonzero) vector that has its direction unchanged (or reversed) by a given linear transformation. More precisely, an eigenvector v of a linear transformation T is scaled by a constant factor λ when the linear transformation is applied to it: T(v) = λv. The corresponding eigenvalue, characteristic value, or characteristic root is the multiplying factor λ (possibly a negative or complex number).
>
> Eigenvalues are the roots of the characteristic polynomial det(A − λI). They are central to solving systems of linear differential equations, stability analysis, vibration analysis and principal axes.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors)

## Equations

$$
\mathbf{Ax}=\lambda\mathbf{x}, \qquad \det(\mathbf{A}-\lambda\mathbf{I})=0, \qquad (\mathbf{A}-\lambda\mathbf{I})\mathbf{x}=\mathbf{0}
$$

For a 2×2 matrix:

$$
\lambda^2 - (\operatorname{tr}\mathbf{A})\,\lambda + \det\mathbf{A} = 0, \qquad \sum\lambda_i=\operatorname{tr}\mathbf{A}, \quad \prod\lambda_i=\det\mathbf{A}
$$

Principal direction of an eigenvector $[x_1,x_2]^T$: $\phi=\tan^{-1}(x_2/x_1)$.

**Examples** (SPCE 5005):

- hw2, #6 — $\begin{bmatrix}1&2\\0&3\end{bmatrix}$ (triangular, so the eigenvalues are on the diagonal): $\lambda=3$, $\mathbf{x}=[1,1]^T$; $\lambda=1$, $\mathbf{x}=[1,0]^T$.
- hw2, #3 — [[Symmetric Matrix|symmetric]] $\begin{bmatrix}7&\sqrt6\\\sqrt6&2\end{bmatrix}$: $\lambda^2-9\lambda+8=0$, so $\lambda=8$ with $[\sqrt6,1]^T$ (principal direction $22.21^\circ$), and $\lambda=1$ with $[1,-\sqrt6]^T$ ($-67.79^\circ$).
- hw2, #1 — [[Orthogonal Matrix|orthogonal]] $\begin{bmatrix}0.8&0.6\\-0.6&0.8\end{bmatrix}$: complex pair $\lambda=0.8\pm0.6i$, eigenvectors $[1,\pm i]^T$.
- exam1, #7 — $\mathbf{C}=\begin{bmatrix}7&2&-1\\2&7&1\\-1&1&8.5\end{bmatrix}$: cofactor expansion of $\det(\mathbf{C}-\lambda\mathbf{I})$ gives $-\lambda^3+22.5\lambda^2-162\lambda+364.5=0$, with roots $\lambda=9, 9, 4.5$. Check: the trace is $22.5 = 9+9+4.5$.

Main use in the course: solving $\mathbf{y}'=\mathbf{Ay}$, see [[Systems of Linear ODEs]] and [[Critical Point Classification]].

Related: [[Determinant]], [[Characteristic Equation]], [[SPCE 5005]]
