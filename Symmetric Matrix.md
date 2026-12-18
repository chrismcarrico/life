> In linear algebra, a symmetric matrix is a square matrix that is equal to its transpose. Formally, A is symmetric ⟺ A = Aᵀ. Because equal matrices have equal dimensions, only square matrices can be symmetric. The entries of a symmetric matrix are symmetric with respect to the main diagonal.
>
> Every real symmetric matrix has real eigenvalues, and eigenvectors from distinct eigenvalues are orthogonal (the spectral theorem).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Symmetric_matrix)

## Equations

$$
\mathbf{A}^T = \mathbf{A} \iff a_{jk} = a_{kj}
$$

Any square matrix splits into symmetric and [[Skew-Symmetric Matrix|skew-symmetric]] parts:

$$
\mathbf{A} = \tfrac12(\mathbf{A}+\mathbf{A}^T) + \tfrac12(\mathbf{A}-\mathbf{A}^T)
$$

**Example** (SPCE 5005, hw2, #3) — $\mathbf{A}=\begin{bmatrix}7&\sqrt6\\\sqrt6&2\end{bmatrix}$ is symmetric. Its eigenvalues $8, 1$ are real, and its eigenvectors $[\sqrt6,1]^T$ and $[1,-\sqrt6]^T$ are orthogonal (dot product 0). See [[Eigenvalues and Eigenvectors]].

Related: [[Transpose]], [[Orthogonal Matrix]], [[SPCE 5005]]
