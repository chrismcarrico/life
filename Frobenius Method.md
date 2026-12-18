> In mathematics, the method of Frobenius, named after Ferdinand Georg Frobenius, is a way to find an infinite series solution for a linear second-order ordinary differential equation of the form z²u″ + p(z)zu′ + q(z)u = 0 in the vicinity of the regular singular point z = 0. One can divide by z² to obtain a differential equation of the form u″ + p(z)/z u′ + q(z)/z² u = 0 which will not be solvable with regular power series methods if either p(z)/z or q(z)/z² is not analytic at z = 0. The Frobenius method enables one to create a power series solution to such a differential equation, provided that p(z) and q(z) are themselves analytic at 0.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Frobenius_method)

## Equations

For $x^2y'' + x\,b(x)\,y' + c(x)\,y = 0$, try

$$
y = x^r\sum_{m=0}^{\infty} a_m x^m, \qquad a_0\neq0
$$

The lowest power of $x$ gives the **indicial equation**:

$$
r(r-1) + b_0 r + c_0 = 0, \qquad b_0=b(0),\ c_0=c(0)
$$

Cases for the roots $r_1, r_2$: (1) they don't differ by an integer, giving two Frobenius series; (2) a double root, where the second solution has a $\ln x$ term; (3) they differ by an integer, where the second solution may have a $\ln x$ term.

**Example** (SPCE 5005, hw7, #7, unfinished) — $y''+(x-1)y=0$, rewritten as $x^2y''+x^2(x-1)y=0$. So $b_0=c_0=0$, the indicial equation is $r(r-1)=0$, and $r=0,1$ (case 3). The roots are an integer apart, but $x=0$ is actually an ordinary point here, so a plain power series $y=\sum a_mx^m$ works. Substituting gives the recurrence $(m+2)(m+1)a_{m+2} = a_m - a_{m-1}$.

Related: [[Power Series Method]], [[SPCE 5005]]
