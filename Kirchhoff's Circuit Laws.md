> Kirchhoff's circuit laws are two equalities that deal with the current and potential difference (commonly known as voltage) in the lumped element model of electrical circuits. They were first described in 1845 by German physicist Gustav Kirchhoff.
>
> The current law (KCL) states that the algebraic sum of currents meeting at a node is zero. The voltage law (KVL) states that the directed sum of the potential differences around any closed loop is zero.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Kirchhoff%27s_circuit_laws)

## Equations

$$
\text{KCL: } \sum_{\text{node}} I_k = 0, \qquad \text{KVL: } \sum_{\text{loop}} R_k I_k = \sum_{\text{loop}} E
$$

Each node and loop gives one linear equation; the resulting system is solved with [[Gaussian Elimination]].

**Examples** (SPCE 5005):

- hw0, #17 — 16 V and 32 V sources: $-i_1-i_2+i_3=0$, $4i_1+i_3=16$, $4i_2+i_3=32$ gives $i_1=2$ A, $i_2=6$ A, $i_3=8$ A.
- exam1, #5 — $-I_1+I_2+I_3=0$, $8I_1+4I_2=36$, $4I_2-12I_3=24$ gives $I_1=\tfrac{30}{11}$ A, $I_2=\tfrac{39}{11}$ A, $I_3=-\tfrac{9}{11}$ A. A negative current means it flows opposite to the assumed direction.
- hw2, #19 — symbolic: a source $E_0$ with $R_1$ and $R_2$ in parallel gives $I_2=E_0/R_1$, $I_3=-E_0/R_2$, $I_1=-E_0/R_1-E_0/R_2$.

Related: [[SPCE 5005]]
