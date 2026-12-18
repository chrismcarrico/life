> In linear algebra, the rank of a matrix A is the dimension of the vector space generated (or spanned) by its columns. This corresponds to the maximal number of linearly independent columns of A. This, in turn, is identical to the dimension of the vector space spanned by its rows. A matrix is said to have full rank if its rank equals the largest possible for a matrix of the same dimensions.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Rank_(linear_algebra))

## Equations

$$
\operatorname{rank}\mathbf{A} = \#\text{ nonzero rows in row echelon form} = \operatorname{rank}\mathbf{A}^T
$$

A system $\mathbf{Ax}=\mathbf{b}$ has a solution iff $\operatorname{rank}\mathbf{A} = \operatorname{rank}[\mathbf{A}\,|\,\mathbf{b}]$. A square $n\times n$ matrix is invertible iff its rank is $n$ (iff $\det\mathbf{A}\neq0$).

**Examples** (SPCE 5005):

- hw1, #1 — $\begin{bmatrix}4&-2&6\\-2&1&-3\end{bmatrix}\to\begin{bmatrix}4&-2&6\\0&0&0\end{bmatrix}$: **rank 1** (row 2 is $-\tfrac12\times$ row 1).
- hw1, #5 — $\begin{bmatrix}0.2&-0.1&0.4\\0&1.1&-0.3\\0.1&0&-2.1\end{bmatrix}$ reduces to $\mathbf{I}$: **rank 3**.
- exam1, #3 — $\begin{bmatrix}9&8&7\\6&5&4\\3&2&1\end{bmatrix}\to\begin{bmatrix}1&8/9&7/9\\0&1&2\\0&0&0\end{bmatrix}$: **rank 2**, not full rank.

Related: [[Gaussian Elimination]], [[Linear Independence]], [[Determinant]], [[SPCE 5005]]
