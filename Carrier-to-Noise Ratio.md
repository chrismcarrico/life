> In telecommunications, the carrier-to-noise ratio, often written CNR or C/N, is the signal-to-noise ratio (SNR) of a modulated signal. The term is used to distinguish the CNR of the radio frequency passband signal from the SNR of an analog base band message signal after demodulation. For example, with FM radio, the strength of the 100 MHz carrier wave with modulations would be considered for CNR, whereas the audio frequency analogue message signal would be for SNR; in each case, compared to the apparent noise. If this distinction is not necessary, the term SNR is often used instead of CNR, with the same definition.
>
> Digitally modulated signals (e.g. QAM or PSK) are basically made of two CW carriers (the I and Q components, which are out-of-phase carriers). In fact, the information (bits or symbols) is carried by given combinations of phase and/or amplitude of the I and Q components. It is for this reason that, in the context of digital modulations, digitally modulated signals are usually referred to as carriers. Therefore, the term carrier-to-noise-ratio (CNR), instead of signal-to-noise-ratio (SNR), is preferred to express the signal quality when the signal has been digitally modulated.
>
> High C/N ratios provide good quality of reception, for example low bit error rate (BER) of a digital message signal, or high SNR of an analog message signal.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Carrier-to-noise_ratio)

## Equations

For a bent-pipe satellite transponder, the overall end-to-end CNR combines the uplink and downlink CNRs (each a power ratio, not dB) in reciprocal fashion:

$$
\frac{1}{(C/N)_o} = \frac{1}{(C/N)_u} + \frac{1}{(C/N)_d}
$$

which in decibels becomes:

$$
CNR_o \,[\text{dB}] = -10\log_{10}\!\left(10^{-CNR_u[\text{dB}]/10} + 10^{-CNR_d[\text{dB}]/10}\right)
$$

**Example** (SPCE 5085, a2, #4.8) — clear-air uplink $CNR_u = 24.0$ dB, downlink $CNR_d = 14.0$ dB gives $CNR_o = 13.59$ dB. With 4 dB of uplink [[Rain Fade]] ($CNR_u = 20.0$ dB), $CNR_o$ drops to $13.03$ dB.

Related to [[Bit Error Rate]] performance:

$$
\text{BER}_{\text{BPSK}} = Q\!\left(\sqrt{2 \cdot \text{CNR}}\right), \qquad \text{BER}_{\text{QPSK}} = Q\!\left(\sqrt{\text{CNR}}\right)
$$

Related: [[SPCE 5085]]
