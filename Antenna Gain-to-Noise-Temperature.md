> Antenna gain-to-noise-temperature (G/T) is a figure of merit in the characterization of antenna performance, where G is the antenna gain in decibels at the receive frequency, and T is the equivalent noise temperature of the receiving system in kelvins. The receiving system noise temperature is the summation of the antenna noise temperature and the RF chain noise temperature from the antenna terminals to the receiver output.
>
> Antenna temperature (Tant) is a parameter that describes how much noise an antenna produces in a given environment. Antenna noise temperature is not the physical temperature of the antenna but rather an expression of the available noise power at the antenna flange. An antenna does not have an intrinsic "antenna temperature" associated with it; rather the temperature depends on its gain pattern and the thermal environment that it is placed in — for instance, the night sky is roughly 4 K, while the value of the temperature pattern in the direction of the Earth's ground is the physical temperature of the Earth's ground. Hence, an antenna's temperature will vary depending on whether it is directional and pointed into space or staring into the sun.
>
> A parameter often encountered in specification sheets for antennas that operate in certain environments is the ratio of gain of the antenna divided by the antenna temperature (or system temperature if a receiver is specified). This parameter is written as G/T, and has the unit dB·K⁻¹. G is the receive antenna gain, and T is the system noise temperature — the sum of the antenna noise temperature and the receiver (LNA) noise temperature.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Antenna_gain-to-noise-temperature)

## Equations

Antenna gain, from aperture efficiency $\eta$, aperture area $A$ (or diameter $D$), and wavelength $\lambda = c/f$:

$$
G = \eta_A \frac{4\pi A}{\lambda^2} = 10\log_{10}\!\left[\eta\left(\frac{\pi D}{\lambda}\right)^2\right]
$$

Figure of merit:

$$
G/T \,[\text{dB/K}] = G\,[\text{dB}] - 10\log_{10}(T \,[\text{K}])
$$

**Examples** (SPCE 5085):

- a2, #4.4 — Ku-band terminal, $G = 34$ dB at 12.5 GHz, $T = 80$ K under clear air: $G/T = 14.97$ dB/K.
- final, #4 — 1.2 m dish, 65% aperture efficiency, 4.2 GHz: $G = 32.58$ dB. With [[Noise Temperature|system noise temperature]] $T = 75$ K: $G/T \approx 13.83$ dB/K.

$T$ here is the system [[Noise Temperature]].

Related: [[SPCE 5085]]
