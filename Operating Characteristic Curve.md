> In statistical hypothesis testing and quality control, the operating characteristic (OC) curve plots the probability of accepting a lot (or failing to reject the null hypothesis) against the true value of the quantity being tested, such as the fraction defective. In acceptance sampling, a sample of n items is drawn from a lot and the lot is accepted if the number of defectives found does not exceed the acceptance number c.
>
> The OC curve shows how well a sampling plan discriminates between good and bad lots; an ideal plan would accept every lot below the acceptable quality level and reject every lot above it.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Acceptance_sampling)

## Equations

Sampling plan $(n, c)$: accept the lot if the number of defectives $X\le c$. With fraction defective $\theta$ and the **Poisson approximation** to the binomial ($\mu = n\theta$):

$$
P(A;\theta) = P(X\le c) \approx e^{-n\theta}\sum_{x=0}^{c}\frac{(n\theta)^x}{x!}
$$

For $c=1$: $P(A;\theta) = e^{-n\theta}(1+n\theta)$.

Producer's risk $\alpha$ is the chance of rejecting a good lot (at the AQL). Consumer's risk $\beta$ is the chance of accepting a bad lot (at the RQL).

**Examples** (SPCE 5005, hw11):

- #1 — $n=20$ knives, $c=1$: $P(A;0.01)=0.9825$, $P(A;0.02)=0.9384$, $P(A;0.1)=0.4060$.
- #2 — increasing to $n=50$ with $c=1$ makes the curve drop much more steeply, so bad lots are rejected more reliably. For example, $P(A;0.05)$ falls from $0.736$ ($n=20$) to $0.287$ ($n=50$). A larger sample discriminates better.

Related: [[Control Chart]], [[Classical Probability]], [[SPCE 5005]]
