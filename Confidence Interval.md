> In statistics, a confidence interval (CI) is a range of values used to estimate an unknown statistical parameter, such as a population mean. Rather than reporting a single point estimate (e.g. "the average screen time is 3 hours per day"), a confidence interval provides a range, such as 2 to 4 hours, along with a specified confidence level, typically 95%.
>
> A 95% confidence level does not imply a 95% probability that the true parameter lies within a particular calculated interval. The confidence level instead reflects the long-run reliability of the method used to generate the interval.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Confidence_interval)

## Equations

Mean of a normal population with **known** $\sigma$, sample size $n$:

$$
\bar{x} - k \le \mu \le \bar{x} + k, \qquad k = c\,\frac{\sigma}{\sqrt n}
$$

| Confidence | $c$ |
|---|---|
| 90% | 1.645 |
| 95% | 1.960 |
| 99% | 2.576 |

(If $\sigma$ is unknown, use the sample $s$ and a $t$-distribution with $n-1$ degrees of freedom.)

**Examples** (SPCE 5005):

- hw10, 25.3 #2 — the data 39, 51, 49, 43, 57, 59 give $\bar x=49.67$; $\sigma=4$, $n=6$.
  - 95%: $k=1.960\cdot4/\sqrt6=3.20$, so $46.47\le\mu\le52.87$.
  - 99%: $k=2.576\cdot4/\sqrt6=4.21$, so $45.46\le\mu\le53.87$.
  - Higher confidence means a wider interval: $2.576/1.960\approx1.31$, so the 99% interval is about 31% longer.
- exam2, #4 — the data 75, 83, 96, 100, 121, 125, 132 ($n=7$) give $\bar x=104.571$ and $s^2=\tfrac{1}{n-1}\sum(x_i-\bar x)^2=478.95$, so $s=21.885$. 95%: $k=1.96\cdot21.885/\sqrt7=16.21$, so $88.36\le\mu\le120.78$.

> [!note] Homework mistake
> The hw wrote the 99% lower bound as 45.26; it's 45.46.

> [!note] exam2 #4
> - The boxed answer labels the variance "$\sigma=478.95$"; that's $\sigma^2$ ($\sigma=21.88$).
> - $\sigma$ was estimated from the sample, so strictly a $t$-interval applies: $t_{6,\,0.975}=2.447$ gives $84.33\le\mu\le124.81$.

Related: [[Control Chart]], [[Probability Density Function]], [[SPCE 5005]]
