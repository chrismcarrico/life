> In electronics, a mixer, or frequency mixer, is an electrical circuit that creates new frequencies from two signals applied to it. In its most common application, two signals are applied to a mixer, and it produces new signals at the sum and difference of the original frequencies. Other frequency components may also be produced in a practical frequency mixer.
>
> Mixers are widely used to shift signals from one frequency range to another, a process known as heterodyning, for convenience in transmission or further signal processing. For example, a key component of a superheterodyne receiver is a mixer used to move received signals to a common intermediate frequency (IF).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Frequency_mixer)

## Equations

Mixing RF with a local oscillator (LO) produces sum and difference frequencies; a band-pass filter keeps the IF:

$$
f_{out} = f_{RF} \pm f_{LO}, \qquad f_{IF} = |f_{RF} - f_{LO}| \;\Longrightarrow\; f_{LO} = f_{RF} \pm f_{IF}
$$

- **Low-side injection**: $f_{LO} = f_{RF} - f_{IF}$
- **High-side injection**: $f_{LO} = f_{RF} + f_{IF}$ (inverts the spectrum)
- The **image frequency** $f_{image} = f_{LO} \pm f_{IF}$ (opposite side of the LO) also mixes to the IF and must be filtered before the mixer.

**Example** (SPCE 5085, final, #3a) — downconvert a 4.864 GHz carrier to a 70 MHz IF: $f_{LO} = 4.794$ GHz (low-side) or $4.934$ GHz (high-side).

A passive mixer has conversion *loss* (e.g. $G_m = -3$ dB), which amplifies the noise contribution of every following stage — see the cascade in [[Noise Temperature]] (final, #3b: $T_S \approx 40.33$ K).

Related: [[SPCE 5085]]
