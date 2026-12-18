> In mathematics, Gaussian elimination, also known as row reduction, is an algorithm for solving systems of linear equations. It consists of a sequence of row-wise operations performed on the corresponding matrix of coefficients. This method can also be used to compute the rank of a matrix, the determinant of a square matrix, and the inverse of an invertible matrix.
>
> The three elementary row operations are: swapping two rows, multiplying a row by a nonzero number, and adding a multiple of one row to another. Using these, a matrix can be brought to row echelon form (Gaussian elimination, followed by back substitution) or all the way to reduced row echelon form (Gauss–Jordan elimination).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Gaussian_elimination)

## Equations

Solve $\mathbf{Ax}=\mathbf{b}$ by row-reducing the augmented matrix:

$$
[\mathbf{A}\,|\,\mathbf{b}] \;\xrightarrow{\text{row ops}}\; [\mathbf{I}\,|\,\mathbf{x}]
$$

The same procedure on $[\mathbf{A}\,|\,\mathbf{I}]$ gives the [[Matrix Inverse|inverse]], and counting the nonzero rows of the echelon form gives the [[Rank (Linear Algebra)|rank]].

**Examples** (SPCE 5005):

- hw0, #3 — $x+y-z=9,\; 8y+6z=-6,\; -2x+4y-6z=40$ gives $x=1,\ y=3,\ z=-5$.
- hw1, #1 — $4x-6y=-11,\; -3x+8y=10$ gives $x=-2,\ y=\tfrac12$.
- hw0, #17 and exam1, #5 — circuits from [[Kirchhoff's Circuit Laws]] become linear systems solved this way.

Related: [[Cramer's Rule]], [[Determinant]], [[SPCE 5005]]
