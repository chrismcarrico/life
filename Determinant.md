> In mathematics, the determinant is a scalar-valued function of the entries of a square matrix. The determinant of a matrix A is commonly denoted det(A), det A, or |A|. Its value characterizes some properties of the matrix and the linear map represented, on a given basis, by the matrix. In particular, the determinant is nonzero if and only if the matrix is invertible and the linear map represented by the matrix is an isomorphism. The determinant of a product of matrices is the product of their determinants (the preceding property is a corollary of this one). The determinant of a matrix A is often denoted det(A), det A, or |A|.
>
> Geometrically, the determinant can be viewed as the volume scaling factor of the linear transformation described by the matrix. This is also the signed volume of the n-dimensional parallelepiped spanned by the column or row vectors of the matrix. The determinant is positive or negative depending on whether the linear map preserves or reverses the orientation of a real vector space.
>
> Determinants occur throughout mathematics. For example, a matrix is often used to represent the coefficients in a system of linear equations, and determinants can be used to solve these equations (Cramer's rule), although other methods of solution are computationally much more efficient. Determinants are used to define the characteristic polynomial of a matrix, whose roots are the eigenvalues.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Determinant)

## Equations

2×2:

$$
\begin{vmatrix}a&b\\c&d\end{vmatrix} = ad - bc
$$

Cofactor (Laplace) expansion along row $j$:

$$
\det\mathbf{A} = \sum_{k=1}^{n} (-1)^{j+k}\, a_{jk}\, M_{jk}
$$

where $M_{jk}$ is the minor, the determinant with row $j$ and column $k$ removed. Key facts: $\det\mathbf{A}\neq0 \iff$ $\mathbf{A}$ is invertible $\iff$ full [[Rank (Linear Algebra)|rank]]. Also $\det(\mathbf{AB})=\det\mathbf{A}\det\mathbf{B}$.

**Examples** (SPCE 5005):

- exam1, #6 — $\det\begin{bmatrix}-1&3&0\\-7&2&1\\-2&4&-3\end{bmatrix}=-59$, used for the [[Matrix Inverse]].
- hw1, #21 — [[Cramer's Rule]] with $D=\begin{vmatrix}3&-5\\6&16\end{vmatrix}=78$.
- exam1, #7 — the characteristic polynomial $\det(\mathbf{C}-\lambda\mathbf{I})$ by cofactor expansion; see [[Eigenvalues and Eigenvectors]].

Related: [[SPCE 5005]]
