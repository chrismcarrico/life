> Effective radiated power (ERP), synonymous with equivalent radiated power, is an IEEE standardized definition of directional radio frequency (RF) power, such as that emitted by a radio transmitter. It is the total power that would have to be radiated by a half-wave dipole antenna to give the same radiation intensity (signal strength, or power flux density, expressed as power per area) as the actual source antenna at a distant receiver located in the direction of the antenna's strongest beam (main lobe). ERP measures the combination of the power emitted by the transmitter and the ability of the antenna to direct that power in a given direction. It is equal to the input power to the antenna multiplied by the gain of the antenna. It is used in electronics and telecommunications, particularly in broadcasting to quantify the apparent power of a broadcasting station experienced by listeners in its reception area.
>
> An alternate parameter that measures the same thing is effective isotropic radiated power (EIRP). Effective isotropic radiated power is the hypothetical power that would have to be radiated by an isotropic antenna to give the same ("equivalent") signal strength as the actual source antenna in the direction of the antenna's strongest beam. The difference between EIRP and ERP is that ERP compares the actual antenna to a half-wave dipole antenna, while EIRP compares it to a theoretical isotropic antenna. Since a half-wave dipole antenna has a gain of about 1.64 (or about 2.15 dB) compared to an isotropic radiator, if ERP and EIRP are expressed as power their relation is EIRP (W) ≈ 1.64 × ERP (W), or in decibels, EIRP (dBm) ≈ ERP (dBm) + 2.15 dB.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Effective_radiated_power)

## Equations

$$
\text{EIRP} \,[\text{dBW}] = P_t \,[\text{dBW}] + G_t \,[\text{dB}]
$$

$$
\text{EIRP (W)} \approx 1.64 \times \text{ERP (W)}, \qquad \text{EIRP (dBm)} \approx \text{ERP (dBm)} + 2.15 \text{ dB}
$$

Related flux density at a distant receiver (relevant to spot-beam satellite antennas):

$$
F = \frac{P_t G_t}{4\pi R^2}
$$

**Example** (SPCE 5085, a2, #4.2) — LEO satellite radiating $P_t = 1.0$ W with $G_t = 35$ dB, $R = 500{,}000$ m: $F = -89.97$ dBW/m², $\text{EIRP} = 35$ dBW.

Feeds directly into the [[Link Budget]] equation.

Related: [[SPCE 5085]]
