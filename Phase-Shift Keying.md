> Phase-shift keying (PSK) is a digital modulation process which conveys data by changing (modulating) the phase of a constant frequency carrier wave. The modulation is accomplished by varying the sine and cosine inputs at a precise time. It is widely used for wireless LANs, RFID and Bluetooth communication.
>
> Any digital modulation scheme uses a finite number of distinct signals to represent digital data. PSK uses a finite number of phases, each assigned a unique pattern of binary digits. Usually, each phase encodes an equal number of bits. Each pattern of bits forms the symbol that is represented by the particular phase. The demodulator, which is designed specifically for the symbol-set used by the modulator, determines the phase of the received signal and maps it back to the symbol it represents, thus recovering the original data. This requires the receiver to be able to compare the phase of the received signal to a reference signal — such a system is termed coherent (and referred to as CPSK).
>
> CPSK requires a complicated demodulator, because it must extract the reference wave from the received signal and keep track of it, to compare each sample to. Alternatively, the phase shift of each symbol sent can be measured with respect to the phase of the previous symbol sent. Because the symbols are encoded in the difference in phase between successive samples, this is called differential phase-shift keying (DPSK). DPSK can be significantly simpler to implement than ordinary PSK, as it is a 'non-coherent' scheme, i.e. there is no need for the demodulator to keep track of a reference wave. A trade-off is that it has more demodulation errors.
>
> QPSK uses four points on the constellation diagram, equispaced around a circle. With four phases, QPSK can encode two bits per symbol, shown in the diagram with Gray coding to minimize the bit error rate (BER) — sometimes misperceived as twice the BER of BPSK. QPSK can be used either to double the data rate compared with a BPSK system while maintaining the same bandwidth of the signal, or to maintain the data-rate of BPSK but halving the bandwidth needed; in this latter case, the BER of QPSK is exactly the same as the BER of BPSK. The engineering penalty is that QPSK transmitters and receivers are more complicated than those for BPSK, though with modern electronics the penalty in cost is very moderate.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Phase-shift_keying)

## Equations

Bit rate vs. symbol rate for $M$-ary PSK ($M=2$ for BPSK, $M=4$ for QPSK):

$$
R_b = R_s \log_2(M)
$$

BER as a function of [[Carrier-to-Noise Ratio|CNR]] (uncoded, using the Gaussian [[Bit Error Rate|Q-function]]):

$$
\text{BER}_{\text{BPSK}} = Q\!\left(\sqrt{2 \cdot \text{CNR}}\right), \qquad \text{BER}_{\text{QPSK}} = Q\!\left(\sqrt{\text{CNR}}\right)
$$

Occupied RF bandwidth when matched [[Root-Raised-Cosine Filter|SRRC]] filters are used at transmit and receive (end-to-end raised-cosine response), rolloff $\alpha$:

$$
B = R_s(1 + \alpha)
$$

**Example** (SPCE 5085, a3, #4) — 14 GHz Ku-band uplink, $R_s = 20$ Msps, $\alpha = 0.20$: $B = 24$ MHz, occupying $13.988\text{–}14.012$ GHz.

Related: [[SPCE 5085]]
