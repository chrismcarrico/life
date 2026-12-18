> In linear algebra, Cramer's rule is an explicit formula for the solution of a system of linear equations with as many equations as unknowns, valid whenever the system has a unique solution. It expresses the solution in terms of the determinants of the (square) coefficient matrix and of matrices obtained from it by replacing one column by the column vector of right-hand sides of the equations.
>
> Cramer's rule is computationally inefficient for large systems, but it is handy for 2×2 and 3×3 systems and for symbolic work, such as solving the transformed equations of a [[Laplace Transform]] problem.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Cramer%27s_rule)

## Equations

$$
x_k = \frac{D_k}{D}, \qquad D=\det\mathbf{A}\neq 0
$$

where $D_k$ is $\det\mathbf{A}$ with column $k$ replaced by $\mathbf{b}$. For 2×2:

$$
D=\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix}=a_{11}a_{22}-a_{12}a_{21}
$$

**Examples** (SPCE 5005):

- hw1, #21 — $3x-5y=15.5,\; 6x+16y=5.0$: $D=78$, $D_x=273$, $D_y=-78$, so $x=3.5$, $y=-1$.
- hw7, #3 — for the Laplace-transformed system, $Y_i=\det A_i/\det A$ with $\det A=(s+5)(s-2)$.

Related: [[Determinant]], [[Gaussian Elimination]], [[SPCE 5005]]
