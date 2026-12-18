> In linear algebra, an orthogonal matrix, or orthonormal matrix, is a real square matrix whose columns and rows are orthonormal vectors. Equivalently, a matrix Q is orthogonal if its transpose is equal to its inverse: Qᵀ = Q⁻¹. Orthogonal matrices preserve lengths and angles; geometrically they are rotations, reflections, or combinations of the two.
>
> The determinant of any orthogonal matrix is +1 or −1, and all its eigenvalues have absolute value 1.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Orthogonal_matrix)

## Equations

$$
\mathbf{A}^T = \mathbf{A}^{-1} \iff \mathbf{A}^T\mathbf{A} = \mathbf{I}, \qquad |\lambda| = 1
$$

2×2 inverse, useful for checking:

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1} = \frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
$$

**Example** (SPCE 5005, hw2, #1) — $\mathbf{A}=\begin{bmatrix}0.8&0.6\\-0.6&0.8\end{bmatrix}$ (a rotation by about −36.87°). $\det\mathbf{A}=1$, $\mathbf{A}^{-1}=\begin{bmatrix}0.8&-0.6\\0.6&0.8\end{bmatrix}=\mathbf{A}^T$, so $\mathbf{A}$ is orthogonal. Its characteristic equation $\lambda^2-1.6\lambda+1=0$ gives the complex eigenvalues $\lambda=0.8\pm0.6i$ ($|\lambda|=1$), with eigenvectors $[1,\pm i]^T$.

> [!note] Homework mistake
> The hw page writes "$\mathbf{A}^T\neq\mathbf{A}^{-1}$". Its own working shows $\mathbf{A}^T=\mathbf{A}^{-1}$, which is the definition of orthogonal.

Related: [[Eigenvalues and Eigenvectors]], [[Matrix Inverse]], [[Determinant]], [[SPCE 5005]]
