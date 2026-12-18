> In radio electronics, especially radar terminology, slant range or slant distance is the line-of-sight distance along a slant direction between two points which are not at the same level relative to a specific datum.
>
> For satellite links, the slant range is the distance from the earth station to the satellite. It is equal to the altitude only when the satellite is directly overhead (nadir/zenith) and grows rapidly toward the horizon, which increases [[Free-Space Path Loss]], atmospheric loss and the [[Doppler Effect|Doppler shift]].
>
> [Wikipedia](https://en.wikipedia.org/wiki/Slant_range)

## Equations

Earth station at sea level, satellite at altitude $h$, elevation angle $El$, Earth radius $R_e$ (law of cosines on the Earth-center / station / satellite triangle):

$$
d = \sqrt{(R_e + h)^2 - (R_e\cos El)^2} \;-\; R_e \sin El
$$

At $El=90°$, $d=h$.

**Example** (SPCE 5085, final, #1.ii) — LEO at $h=600$ km, $El=10°$: the course table gives $d\approx1942$ km. The formula above gives $\approx1932$ km with $R_e=6378$ km. The table value was used for $L_{FSPL}=187.75$ dB (vs. 177.55 dB at nadir), see [[Free-Space Path Loss]] and [[Link Budget]].

Related: [[Geostationary Orbit]], [[Atmospheric Absorption]], [[SPCE 5085]]
