> Control charts are graphical plots used in production control to determine whether quality and manufacturing processes are being controlled under stable conditions (ISO 7870-1). The hourly status is arranged on the graph, and the occurrence of abnormalities is judged based on the presence of data that differs from the conventional trend or deviates from the control limit line. Control charts are also known as Shewhart charts (after Walter A. Shewhart) or process-behavior charts.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Control_chart)

## Equations

Chart for the mean, with samples of size $n$, target $\mu_0$ and known $\sigma$ (Kreyszig uses the 99% limits):

$$
\text{LCL} = \mu_0 - 2.58\,\frac{\sigma}{\sqrt n}, \qquad \text{UCL} = \mu_0 + 2.58\,\frac{\sigma}{\sqrt n}
$$

Plot each sample mean $\bar x_i$. A point outside $[\text{LCL},\text{UCL}]$ means the process is **out of control** and should be investigated. (Three-sigma limits, $\pm3\sigma/\sqrt n$, are the common industrial alternative.)

**Example** (SPCE 5005, hw11, #9) — $\mu_0=3.500$, $\sigma^2=0.0004$ ($\sigma=0.02$), $n=2$:
LCL $=3.4635$ and UCL $=3.5365$. The 8 sample means range from 3.475 to 3.510, all inside the limits, so the process is **in control**.

Related: [[Confidence Interval]], [[Operating Characteristic Curve]], [[SPCE 5005]]
