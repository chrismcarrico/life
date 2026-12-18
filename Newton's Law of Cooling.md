> In the study of heat transfer, Newton's law of cooling is a physical law which states that the rate of heat loss of a body is directly proportional to the difference in the temperatures between the body and its environment. The law is frequently qualified to include the condition that the temperature difference is small and the nature of heat transfer mechanism remains the same.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Newton%27s_law_of_cooling)

## Equations

$$
\frac{dT}{dt} = k\,(T - T_A) \quad\Longrightarrow\quad T(t) = T_A + C e^{kt}
$$

$C = T(0)-T_A$. Use a second measurement to find $k$ (here $k<0$).

**Examples** (SPCE 5005):

- hw4, #25 — a thermometer reads 5°C and is placed in a 22°C room. It reads 12°C after 1 minute. $T=22-17e^{kt}$ with $k=\ln(10/17)\approx-0.5306$. It reads 21.9°C at $t=\ln(0.1/17)/k\approx$ **9.68 min**.
- exam1, #1 — a body is found at 90°F, and 87°F one hour later, in a 70°F room. $T=70+20e^{ct}$ with $c=\ln(17/20)=-0.1625$. Setting $T=98.6$°F gives $t\approx$ **−2.20 h**, so death was about 2 h 12 min before discovery.

> [!note] Homework mistake
> hw4 #25 divided by a mistyped 0.53306 and got 9.6345 min; the correct value is about 9.68 min.

Related: [[Separation of Variables]], [[Exponential Decay]], [[SPCE 5005]]
