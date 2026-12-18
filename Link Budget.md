> A link budget is an accounting of all of the power gains and losses that a communication signal experiences in a telecommunication system; from a transmitter, through a communication medium such as radio waves, cables, waveguides, or optical fibers, to the receiver. It is an equation giving the received power from the transmitter power, after the attenuation of the transmitted signal due to propagation, as well as the antenna gains and feedline and other losses, and amplification of the signal in the receiver or any repeaters it passes through. A link budget is a design aid, calculated during the design of a communication system to determine the received power, to ensure that the information is received intelligibly with an adequate signal-to-noise ratio. In most real-world systems the losses must be estimated to some degree, and may vary. A link margin is therefore specified as a safety margin between the received power and minimum power required by the receiver to accurately detect the signal. The link margin is chosen based on the anticipated severity of a communications drop out and can be reduced by the use of mitigating techniques such as antenna diversity or multiple-input and multiple-output (MIMO).
>
> A simple link budget equation looks like this: Received power (dBm) = transmitted power (dBm) + gains (dB) − losses (dB). Power levels are expressed in dBm; power gains and losses are expressed in decibels (dB), which is a logarithmic measurement, so adding decibels is equivalent to multiplying the actual power ratios.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Link_budget)

## Equations

Received power, in terms of [[Effective Radiated Power|EIRP]], receive gain, [[Free-Space Path Loss]], and atmospheric/[[Rain Fade]] loss:

$$
P_r \,[\text{dBW}] = \text{EIRP} \,[\text{dBW}] + G_r \,[\text{dB}] - L_{FSPL} \,[\text{dB}] - L_{atm} \,[\text{dB}]
$$

Equivalently, expanding EIRP into transmit power and transmit gain:

$$
P_r \,[\text{dBW}] = P_t \,[\text{dBW}] + G_t \,[\text{dB}] + G_r \,[\text{dB}] - L_{FSPL} \,[\text{dB}] - L_{atm} \,[\text{dB}]
$$

**Example** (SPCE 5085, final exam 1.iv) — LEO at 600 km, Ka-band, $P_t = 10$ dBW, $G_t = 4$ dBi, $G_r = 6$ dBi:

- Nadir: $L_{FSPL} = 177.55$ dB, $L_{atm} = 5$ dB $\Rightarrow P_r = -162.55$ dBW
- 10° elevation: $L_{FSPL} = 187.75$ dB, $L_{atm} = 28.79$ dB $\Rightarrow P_r = -196.54$ dBW

**Link margin** — how much the received CNR exceeds the minimum CNR needed for the target [[Bit Error Rate]]:

$$
\text{Margin}\,[\text{dB}] = \text{CNR}_{received}\,[\text{dB}] - \text{CNR}_{required}\,[\text{dB}]
$$

**More examples** (SPCE 5085):

- a2, #4.2 — $\text{EIRP}=35$ dBW, $G_r=30$ dB, $L_{FSPL}=158.47$ dB (500 km, 4 GHz): $P_r=-93.47$ dBW $=4.5\times10^{-10}$ W.
- a3, #3 — Ku-band DBS-TV downlink budget (Pratt Table 4.6a) rebuilt as a spreadsheet. QPSK rate-½ at CNR ≈ 14 dB gives BER ≈ $10^{-7}$, appropriate for broadcast. Raising the transponder from 160 W to 170 W (22.3 dBW) gives CNR 15.8 dB and a link margin of 7.5 dB.

Related: [[Parabolic Antenna]], [[Noise Temperature]], [[Atmospheric Absorption]], [[Slant Range]], [[SPCE 5085]]
