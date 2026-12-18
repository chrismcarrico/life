> In linear algebra, an invertible matrix (non-singular, non-degenerate or regular) is a square matrix that has an inverse. In other words, if a matrix is invertible, it can be multiplied by another matrix to yield the identity matrix. A square matrix is invertible if and only if its determinant is nonzero.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Invertible_matrix)

## Equations

$$
\mathbf{AA}^{-1} = \mathbf{A}^{-1}\mathbf{A} = \mathbf{I}, \qquad (\mathbf{AB})^{-1}=\mathbf{B}^{-1}\mathbf{A}^{-1}
$$

Gauss–Jordan method:

$$
[\mathbf{A}\,|\,\mathbf{I}] \;\xrightarrow{\text{row ops}}\; [\mathbf{I}\,|\,\mathbf{A}^{-1}]
$$

Cofactor formula: $\mathbf{A}^{-1} = \dfrac{1}{\det\mathbf{A}}\operatorname{adj}\mathbf{A}$. For 2×2: $\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\dfrac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$.

**Examples** (SPCE 5005):

- exam1, #6 — $\mathbf{B}=\begin{bmatrix}-1&3&0\\-7&2&1\\-2&4&-3\end{bmatrix}$, $\det\mathbf{B}=-59$:
  $\mathbf{B}^{-1}=\tfrac{1}{59}\begin{bmatrix}10&-9&-3\\23&-3&-1\\24&2&-19\end{bmatrix}$. Checked with $\mathbf{BB}^{-1}=\mathbf{I}$.
- hw1, #5 — $\mathbf{A}=\begin{bmatrix}1&0&0\\2&1&0\\5&4&1\end{bmatrix}$ gives $\mathbf{A}^{-1}=\begin{bmatrix}1&0&0\\-2&1&0\\3&-4&1\end{bmatrix}$.

> [!note] Homework mistake
> In hw1 #5 the boxed answer had $-5$ in entry (3,1). The row operation that cleared the 4 in row 3 wasn't applied to the right-hand block, so the result should be $5-8=-3$, negated to $+3$. Always check $\mathbf{AA}^{-1}$ entry by entry: (3,1) of the boxed answer gives $-8$, not $0$.

Related: [[Gaussian Elimination]], [[Determinant]], [[Orthogonal Matrix]], [[SPCE 5005]]
