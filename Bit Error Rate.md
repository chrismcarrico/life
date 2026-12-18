> In digital transmission, the number of bit errors is the number of received bits of a data stream over a communication channel that have been altered due to noise, interference, distortion or bit synchronization errors.
>
> The bit error rate (BER) is the number of bit errors per unit time. The bit error ratio (also BER) is the number of bit errors divided by the total number of transferred bits during a studied time interval. Bit error ratio is a unitless performance measure, often expressed as a percentage.
>
> The bit error probability pe is the expected value of the bit error ratio. The bit error ratio can be considered as an approximate estimate of the bit error probability. This estimate is accurate for a long time interval and a high number of bit errors.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Bit_error_rate)

## Equations

Using the Gaussian Q-function (in terms of the complementary error function):

$$
Q(x) = \frac{1}{2}\operatorname{erfc}\!\left(\frac{x}{\sqrt{2}}\right)
$$

BER as a function of [[Carrier-to-Noise Ratio|CNR]] for uncoded BPSK and QPSK:

$$
\text{BER}_{\text{BPSK}} = Q\!\left(\sqrt{2 \cdot \text{CNR}}\right), \qquad \text{BER}_{\text{QPSK}} = Q\!\left(\sqrt{\text{CNR}}\right)
$$

**Examples** (SPCE 5085):

- a3, #5 — graphically (Fig. 5.13), $\text{CNR} \approx 11$ dB gives $\text{BER} \approx 10^{-6}$ for [[Phase-Shift Keying|BPSK]]; $\text{CNR} \approx 15$ dB gives $\text{BER} \approx 10^{-8}$ for QPSK.
- final, #2.0 — CNR vs. BER curves generated from 5–15 dB using the formulas above.

Related: [[SPCE 5085]]
