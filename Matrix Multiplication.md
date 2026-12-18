> In mathematics, specifically in linear algebra, matrix multiplication is a binary operation that produces a matrix from two matrices. For matrix multiplication, the number of columns in the first matrix must be equal to the number of rows in the second matrix. The resulting matrix, known as the matrix product, has the number of rows of the first and the number of columns of the second matrix. The product of matrices A and B is denoted as AB.
>
> Matrix multiplication is not commutative: in general AB ≠ BA, even when both products are defined. It is, however, associative and distributive over matrix addition.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Matrix_multiplication)

## Equations

For $\mathbf{A}$ ($m\times n$) and $\mathbf{B}$ ($n\times p$), the product $\mathbf{AB}$ is $m\times p$:

$$
(\mathbf{AB})_{jk} = \sum_{l=1}^{n} a_{jl}\, b_{lk}
$$

Defined only when the inner dimensions match. Addition $\mathbf{A}+\mathbf{B}$ is defined only for equal sizes.

Transpose of a product reverses the order:

$$
(\mathbf{AB})^T = \mathbf{B}^T\mathbf{A}^T
$$

**Examples** (SPCE 5005):

- hw0, #11 — $\mathbf{A}=\begin{bmatrix}4&-2&3\\-2&1&6\\1&2&2\end{bmatrix}$, $\mathbf{B}=\begin{bmatrix}1&-3&0\\-3&1&0\\0&0&-2\end{bmatrix}$:
  $\mathbf{AB}=\begin{bmatrix}10&-14&-6\\-5&7&-12\\-5&-1&-4\end{bmatrix} \neq \mathbf{BA}=\begin{bmatrix}10&-5&-15\\-14&7&-3\\-2&-4&-4\end{bmatrix}$. Because $\mathbf{B}$ is [[Symmetric Matrix|symmetric]], $\mathbf{AB}^T=\mathbf{AB}$.
- hw1, #13 — $\mathbf{C}$ is $3\times2$, $\mathbf{B}$ is $3\times3$: $\mathbf{BC}$ is defined ($3\times2$), but $\mathbf{CB}$ is **undefined** (inner sizes 2 ≠ 3).
- hw0, #15 — $\mathbf{C} + 0\mathbf{w}$ is undefined: a $3\times2$ matrix can't be added to a $3\times1$ vector.

Related: [[Transpose]], [[Matrix Inverse]], [[SPCE 5005]]
