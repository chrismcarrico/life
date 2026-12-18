> Electromagnetic absorption by water vapor and oxygen in the atmosphere attenuates radio signals, increasingly so at microwave and millimeter-wave frequencies. Water vapor has a resonant absorption line near 22.235 GHz and oxygen has a dense band of lines near 60 GHz (and a single line at 118.75 GHz), separated by relatively transparent "windows" such as the region around 30–35 GHz.
>
> Because the absorption is caused by gas molecules along the whole path, it is present even in clear sky and grows with the length of the slant path through the troposphere — i.e. it is much worse at low elevation angles.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Electromagnetic_absorption_by_water)

## Equations

With specific (per-km) attenuation $\gamma$ and an effective atmosphere thickness $h$ crossed at elevation $El$ (flat-earth approximation):

$$
L_{atm}\,[\text{dB}] = \gamma\,[\text{dB/km}] \times \frac{h}{\sin(El)}
$$

**Examples** (SPCE 5085):

- a4, #7.2 — clear-sky slant-path attenuation is *higher at 22 GHz than at 30 GHz* because 22 GHz sits on the water-vapor resonance and 30 GHz is in a window. For the same reason, small (1–2 dB) fades occur more often at 22 GHz: the water-vapor contribution dominates over rain at that level.
- final, #1.iii — $\gamma = 0.25$ dB/km through a 20 km troposphere: nadir $L_{atm}=5$ dB; at 10° elevation the path is $20/\sin10° = 115.2$ km, so $L_{atm}=28.79$ dB.

Adds to [[Rain Fade]] in the $L_{atm}$ term of the [[Link Budget]]. Low-elevation path length: see [[Slant Range]].

Related: [[SPCE 5085]]
