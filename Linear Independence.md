> In the theory of vector spaces, a set of vectors is said to be linearly independent if there exists no nontrivial linear combination of the vectors that equals the zero vector. If such a linear combination exists, then the vectors are said to be linearly dependent. These concepts are central to the definition of dimension.
>
> The same idea applies to functions: two solutions of a second-order linear ODE form a basis of the solution space exactly when they are linearly independent, which can be tested with the Wronskian.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Linear_independence)

## Equations

$c_1y_1+c_2y_2=0 \Rightarrow c_1=c_2=0$. For two functions: independent iff $y_1/y_2 \neq$ const (the proportionality test).

Wronskian test for solutions of $y''+p(x)y'+q(x)y=0$:

$$
W(y_1,y_2) = \begin{vmatrix} y_1 & y_2 \\ y_1' & y_2' \end{vmatrix} = y_1y_2' - y_2y_1' \neq 0
$$

**Example** (SPCE 5005, hw4, #15) — $y_1=\cos2.5x$ and $y_2=\sin2.5x$ both satisfy $4y''+25y=0$ (substitute: $4(-6.25y)+25y=0$ ✓). Their ratio is $\cot2.5x\neq$ const, so they're independent and form a basis. Equivalently $W = 2.5 \neq 0$.

For vectors, the number of independent rows is the [[Rank (Linear Algebra)|rank]].

Related: [[Superposition Principle]], [[Characteristic Equation]], [[Determinant]], [[SPCE 5005]]
