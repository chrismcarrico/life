> In electronics, noise temperature is one way of expressing the level of available noise power introduced by a component or source. The power spectral density of the noise is expressed in terms of the temperature (in kelvins) that would produce that level of Johnson–Nyquist noise: PN/B = kB·T, where PN is the noise power (in watts), B is the total bandwidth (in hertz) over which that noise power is measured, kB is the Boltzmann constant (1.381×10⁻²³ J/K), and T is the noise temperature (in kelvins).
>
> Thus the noise temperature is proportional to the power spectral density of the noise, PN/B — that is, the power that would be absorbed from the component or source by a matched load. Noise temperature is generally a function of frequency, unlike that of an ideal resistor, which is simply equal to the actual temperature of the resistor at all frequencies.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Noise_temperature)

## Equations

$$
\frac{P_N}{B} = k_B T
$$

**System noise temperature** — the equivalent noise temperature of a cascade of stages (e.g. RF amplifier → mixer → IF amplifier), referred to the input, combines each stage's own noise temperature divided by the gain of every preceding stage:

$$
T_S = T_{RF} + T_{in} + \frac{T_m}{G_{RF}} + \frac{T_{IF}}{G_m G_{RF}}
$$

where $T_{in}$ is the antenna/input noise temperature, $T_{RF}$, $T_m$, $T_{IF}$ are the noise temperatures of the RF stage, mixer, and IF stage, and $G_{RF}$, $G_m$ are their (linear) gains.

**Example** (SPCE 5085, a3, #1) — $T_{in}=20$ K, $T_{RF}=45$ K, $T_m=450$ K, $T_{IF}=800$ K, $G_m = 1$ dB, $G_{RF}=20$ dB, $G_{IF}=30$ dB (linear: $G_m=1.259$, $G_{RF}=100$) gives $T_S \approx 75.85$ K.

**Example** (SPCE 5085, final, #3b) — LNA $G_{LNA}=30$ dB (1000), lossy [[Frequency Mixer|mixer]] $G_m=-3$ dB (0.501), $T_{in}=25$ K, $T_{rf}=15$ K, $T_m=30$ K, $T_{IF}=150$ K:
$T_S = 15 + 25 + \tfrac{30}{1000} + \tfrac{150}{1000\times0.501} \approx 40.33$ K. A high-gain LNA first makes the later stages almost irrelevant. A lossy mixer ($G<1$) *increases* the contribution of everything after it.

Used together with antenna gain in the [[Antenna Gain-to-Noise-Temperature|G/T]] figure of merit.

Related: [[SPCE 5085]]
