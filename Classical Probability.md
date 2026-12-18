> The classical definition or interpretation of probability is identified with the works of Jacob Bernoulli and Pierre-Simon Laplace. As stated in Laplace's Théorie analytique des probabilités: "The probability of an event is the ratio of the number of cases favorable to it, to the number of all cases possible when nothing leads us to expect that any one of these cases should occur more than any other, which renders them, for us, equally possible."
>
> [Wikipedia](https://en.wikipedia.org/wiki/Classical_definition_of_probability)

## Equations

For a sample space of $n$ equally likely outcomes:

$$
P(E) = \frac{\#\text{ outcomes in } E}{n}, \qquad P(E^c) = 1 - P(E)
$$

Addition rule: $P(A\cup B)=P(A)+P(B)-P(A\cap B)$. Multiplication rule: $P(A\cap B)=P(A)P(B\mid A)$.

Use the **complement** when the event you want has many cases and its complement has few.

**Example** (SPCE 5005, hw10, 24.3 #1) — three fair dice give $6^3=216$ outcomes.
- Sum $\ge 17$: $(6,6,6)$ once and $(6,6,5)$ three ways, 4 outcomes in all. So $P(\text{sum}\le16)=1-\tfrac{4}{216}=\tfrac{53}{54}$.
- Sum $\ge 16$ adds $(6,6,4)$ and $(6,5,5)$, three ways each, for 10 outcomes. So $P(\text{sum}<16)=1-\tfrac{10}{216}=\tfrac{103}{108}$.

> [!note] Watch the inequality
> The problem was written as "< 16" but the hw answer computed ≤ 16.

Related: [[Permutations]], [[Probability Density Function]], [[SPCE 5005]]
