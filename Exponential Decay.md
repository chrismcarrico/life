> A quantity is subject to exponential decay if it decreases at a rate proportional to its current value. Symbolically, this process can be expressed by the following differential equation, where N is the quantity and λ (lambda) is a positive rate called the exponential decay constant: dN/dt = −λN. The solution to this equation is N(t) = N₀e^(−λt).
>
> The half-life t½ is the time required for the decaying quantity to fall to one half of its initial value. Exponential growth is the same model with a positive rate constant; its counterpart is the doubling time.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Exponential_decay)

## Equations

$$
\frac{dy}{dt} = -ky \;\Rightarrow\; y = y_0 e^{-kt}, \qquad t_{1/2} = \frac{\ln 2}{k}
$$

Growth: $y' = ky \Rightarrow y=y_0e^{kt}$, with doubling time $t_d=\ln2/k$.

**Examples** (SPCE 5005):

- hw3, #17 — radium-226 with $k=1.4\times10^{-11}\ \text{s}^{-1}$: $t_{1/2}=\ln2/k = 4.95\times10^{10}$ s, about **1570 years**.
- hw3, #19 — bacteria that double every week: $y(1)=2y_0$ gives $k=\ln2$, so $y=y_0e^{(\ln2)t}=y_0\,2^t$.

Solved by [[Separation of Variables]]. [[Newton's Law of Cooling]] is exponential decay of the temperature difference.

Related: [[SPCE 5005]]
