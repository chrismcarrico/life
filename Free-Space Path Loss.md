> In telecommunications, the free-space path loss (FSPL) (also known as free-space loss, FSL) is the decrease in signal strength of a signal traveling between two antennas on a line-of-sight path through free space, which occurs because the signal spreads out as it propagates. The "Standard Definitions of Terms for Antennas", IEEE Std 145-1993, defines free-space loss as "The loss between two isotropic radiators in free space, expressed as a power ratio."
>
> Free-space path loss increases with the square of the distance between the antennas because radio waves spread out following an inverse square law. It decreases with the square of the wavelength of the radio waves, and does not include any power loss in the antennas themselves due to imperfections such as resistance or losses due to interaction with the environment such as atmospheric absorption.
>
> The FSPL is rarely used standalone, but rather as a part of the Friis transmission formula, which includes the gain of antennas. It is a major factor used in power link budgets to analyze radio communication systems, to ensure that sufficient radio power reaches the receiver so that the received signal is intelligible.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Free-space_path_loss)

## Equations

$$
L_{FSPL} \,[\text{dB}] = 20\log_{10}\!\left(\frac{4\pi R}{\lambda}\right) = 20\log_{10}\!\left(\frac{4\pi R f}{c}\right), \qquad \lambda = \frac{c}{f}
$$

**Examples** (SPCE 5085):

- a2, #4.1 — downlink at $R = 38{,}500$ km, $f = 4$ GHz: $L_{FSPL} = 196.20$ dB. Uplink at $f = 6$ GHz: $L_{FSPL} = 199.72$ dB.
- final, #1.i — LEO at 600 km altitude, Ka-band (30 GHz), nadir: $L_{FSPL} = 177.55$ dB. At 10° elevation ($R \approx 1942$ km): $L_{FSPL} = 187.75$ dB.

Used as an input to the [[Link Budget]] equation.

Related: [[SPCE 5085]]
