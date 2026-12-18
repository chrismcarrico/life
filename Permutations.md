> In mathematics, a permutation of a set can mean one of two different things: an arrangement of its members in a sequence or linear order, or the act or process of changing the linear order of an ordered set. The number of permutations of n distinct objects is n factorial, usually written as n!, which means the product of all positive integers less than or equal to n.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Permutation)

## Equations

$$
n! \text{ arrangements of } n \text{ objects}, \qquad {}_nP_k = \frac{n!}{(n-k)!}, \qquad \binom{n}{k} = \frac{n!}{k!\,(n-k)!}
$$

Order matters for permutations and doesn't for combinations $\binom nk$.

**Examples** (SPCE 5005):

- hw10, 24.4 #11 — assigning 10 drivers to 10 buses: $10! = 3{,}628{,}800$ ways.
- exam2, #3 — a committee of 4 from Adams, Burke, Cobb, Dolby, Evans, Fillmore: $\binom64=15$ committees, $\binom54=5$ without Burke, so $P(\text{Burke not on it})=\tfrac{5}{15}=\tfrac13$. See [[Classical Probability]].

Related: [[Classical Probability]], [[SPCE 5005]]
