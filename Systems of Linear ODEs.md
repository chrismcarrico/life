> In mathematics, a system of linear differential equations with constant coefficients can be written as y′ = Ay, where A is a constant matrix. When A has n linearly independent eigenvectors, the general solution is a linear combination of terms of the form x e^(λt), where λ is an eigenvalue of A and x a corresponding eigenvector. More generally the solution is given by the matrix exponential, y(t) = e^(At) y(0).
>
> Any nth-order linear ODE can be converted into a first-order system of n equations, which is how most numerical solvers and much of the theory treat them.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Matrix_differential_equation)

## Equations

$$
\mathbf{y}' = \mathbf{A}\mathbf{y} \quad\Longrightarrow\quad \mathbf{y} = c_1\mathbf{x}^{(1)}e^{\lambda_1 t} + c_2\mathbf{x}^{(2)}e^{\lambda_2 t}
$$

where $(\lambda_i, \mathbf{x}^{(i)})$ are the eigenpairs of $\mathbf{A}$ ([[Eigenvalues and Eigenvectors]]).

**Reduce a 2nd-order ODE to a system**: let $y_1=y$ and $y_2=y'$. Then $y''+ay'+by=0$ becomes

$$
\begin{bmatrix}y_1\\y_2\end{bmatrix}' = \begin{bmatrix}0 & 1\\ -b & -a\end{bmatrix}\begin{bmatrix}y_1\\y_2\end{bmatrix}
$$

**Examples** (SPCE 5005):

- hw5, #11 (reduction) — $4y''-15y'-4y=0$ gives $\mathbf{A}=\begin{bmatrix}0&1\\1&15/4\end{bmatrix}$, with $\lambda=4, -\tfrac14$. So $\mathbf{y}=c_1[1,4]^Te^{4t}+c_2[1,-\tfrac14]^Te^{-t/4}$.
- hw5, #3 — $y_1'=y_1+2y_2$, $y_2'=\tfrac12y_1+y_2$: $\lambda=2,0$, so $y_1=2c_1e^{2t}+2c_2$ and $y_2=c_1e^{2t}-c_2$.
- hw5, #11 ([[Initial Value Problem|IVP]]) — $\mathbf{A}=\begin{bmatrix}2&5\\-\tfrac12&-\tfrac32\end{bmatrix}$, $\mathbf{y}(0)=[-12,0]^T$: $\lambda=1,-\tfrac12$ with $[5,-1]^T$ and $[2,-1]^T$. Then $c_1=-4$, $c_2=4$, so $y_1=-20e^{t}+8e^{-t/2}$ and $y_2=4e^{t}-4e^{-t/2}$.
- exam1, #4 (two-tank mixing; salt flow rate = concentration × flow rate) — $\mathbf{y}'=\tfrac{1}{110}\begin{bmatrix}-16&6\\16&-16\end{bmatrix}\mathbf{y}$, $\mathbf{y}(0)=[150,0]^T$. The bracketed matrix has eigenvalues $-16\pm4\sqrt6$ with eigenvectors $[3,\pm2\sqrt6]^T$, and $c_1=c_2=25$. The system's eigenvalues are $\lambda_\pm=(-16\pm4\sqrt6)/110\approx-0.0564,\,-0.2345$:
  $y_1=75\,(e^{\lambda_+t}+e^{\lambda_-t})$, $y_2=50\sqrt6\,(e^{\lambda_+t}-e^{\lambda_-t})$.
- hw7, #3 — the same kind of system solved with the [[Laplace Transform]] instead.
- exam2, #1 — exam1's tank setup with 100 gal tanks and 160 lb, solved with the [[Laplace Transform]]: $\mathbf{A}=\tfrac{1}{100}\begin{bmatrix}-16&6\\16&-16\end{bmatrix}$, eigenvalues $-0.16\pm0.04\sqrt6\approx-0.062,\,-0.258$. $y_1=80(e^{-0.062t}+e^{-0.258t})$, $y_2=130.64\,(e^{-0.062t}-e^{-0.258t})$ — the same $3:\sqrt6$ eigenvector shape as exam1 ($80\cdot2\sqrt6/3\approx130.64$).

> [!note] Homework mistakes
> - hw5 #11: the first exponent was written $e^{-4t}$, but $\lambda=4$ gives $e^{4t}$.
> - exam1 #4: the scalar $\tfrac{1}{110}$ multiplies the eigenvalues. Eigenvalues of $c\mathbf{M}$ are $c\lambda_{\mathbf{M}}$, and the eigenvectors don't change.

Related: [[Critical Point Classification]], [[Harmonic Oscillator]], [[SPCE 5005]]
