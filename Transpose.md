> In linear algebra, the transpose of a matrix is an operator which flips a matrix over its diagonal; that is, it switches the row and column indices of the matrix A by producing another matrix, often denoted by Aᵀ.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Transpose)

## Equations

$$
(\mathbf{A}^T)_{jk} = a_{kj}, \qquad (\mathbf{A}^T)^T=\mathbf{A}, \qquad (\mathbf{AB})^T=\mathbf{B}^T\mathbf{A}^T
$$

The transpose classifies special square matrices:

| Type | Condition |
|---|---|
| [[Symmetric Matrix]] | $\mathbf{A}^T = \mathbf{A}$ |
| [[Skew-Symmetric Matrix]] | $\mathbf{A}^T = -\mathbf{A}$ |
| [[Orthogonal Matrix]] | $\mathbf{A}^T = \mathbf{A}^{-1}$ |

**Example** (SPCE 5005, hw1, #13) — $\mathbf{C}=\begin{bmatrix}0&1\\3&2\\-2&0\end{bmatrix}$: $\mathbf{CC}^T=\begin{bmatrix}1&2&0\\2&13&-6\\0&-6&4\end{bmatrix}$. A product $\mathbf{MM}^T$ is always symmetric.

Related: [[Matrix Multiplication]], [[SPCE 5005]]
