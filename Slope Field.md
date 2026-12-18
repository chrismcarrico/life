> A slope field (also called a direction field) is a graphical representation of the solutions to a first-order differential equation of a scalar function. Solutions to a slope field are functions drawn as solid curves. A slope field shows the slope of a differential equation at certain vertical and horizontal intervals on the x-y plane, and can be used to determine the approximate tangent slope at a point on a curve, where the curve is some solution to the differential equation.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Slope_field)

## Equations

For $y'=f(x,y)$, draw a short segment of slope $f(x,y)$ at each grid point. Solution curves are tangent to the segments everywhere.

For an autonomous equation $y'=f(y)$, the **equilibrium solutions** are the constant solutions where $f(y)=0$.

**Example** (SPCE 5005, hw3, #3) — $y'=1-y^2$. The equilibria are $y=\pm1$. The slope is 1 at $y=0$ and 0.75 at $y=\tfrac12$. Curves through $(0,0)$ and $(2,\tfrac12)$ are S-shaped, rise between the two equilibria, and approach $y=1$ as $x\to\infty$. So $y=1$ is stable and $y=-1$ is unstable.

[[Euler Method]] is a slope field followed step by step.

Related: [[Initial Value Problem]], [[SPCE 5005]]
