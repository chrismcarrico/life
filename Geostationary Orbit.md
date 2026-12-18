> A geostationary orbit, also referred to as a GEO or GSO, is a circular geosynchronous orbit 35,786 km (22,236 mi) in altitude above Earth's equator, 42,164 km (26,199 mi) in radius from Earth's center, and following the direction of Earth's rotation.
>
> An object in such an orbit has an orbital period equal to Earth's rotational period, one sidereal day, and so to ground observers it appears motionless, in a fixed position in the sky. The concept of a geostationary orbit was popularised by the science fiction writer Arthur C. Clarke in the 1940s as a way to revolutionise telecommunications, and the first satellite to be placed in this kind of orbit was launched in 1963.
>
> Communications satellites are often placed in a geostationary orbit so that Earth-based satellite antennas do not have to rotate to track them but can be pointed permanently at the position in the sky where the satellites are located. Weather satellites are also placed in this orbit for real-time monitoring and data collection, as are navigation satellites in order to provide a known calibration point and enhance positioning accuracy.
>
> Geostationary satellites are launched via a temporary orbit, and then placed in a "slot" above a particular point on the Earth's surface. The satellite requires periodic station-keeping to maintain its position. Modern retired geostationary satellites are placed in a higher graveyard orbit to avoid collisions.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Geostationary_orbit)

## Equations

For a circular orbit of radius $r = R_{Earth} + h$ around a body with gravitational parameter $GM$:

$$
\omega = \sqrt{\frac{GM}{r^3}}, \qquad T = \frac{2\pi}{\omega}, \qquad v = \omega r
$$

**Example** (SPCE 5085, a1, #2.2) — circular orbit at $h = 350$ km ($r = 6728.137$ km): $\omega = 0.0010087$ rad/s, $T = 103.79$ min, $v = 6786$ m/s. For GEO ($r = 42{,}164$ km), $T$ works out to one sidereal day, as noted above.

**Look angles** from an earth station to a GEO satellite — central angle $\gamma$ between the station and the sub-satellite point, then elevation and azimuth:

$$
\gamma = \cos^{-1}\!\big[\cos(\text{lat}_{gs})\cos(\text{lon}_{sat} - \text{lon}_{gs})\big]
$$

$$
\text{El} = \tan^{-1}\!\left(\frac{R_{GEO}/R_{Earth} - \cos\gamma}{\sin\gamma}\right) - \gamma
$$

where $R_{GEO}/R_{Earth} \approx 6.61073$. The azimuth is derived from an intermediate angle $\tan^{-1}\!\big(\tan|\Delta\text{lon}| / \sin(\text{lat}_{gs})\big)$, adjusted by quadrant depending on the relative positions of the satellite and earth station.

**Example** (SPCE 5085, a1, #2.11) — GEO satellite at 109° W, earth station near Blacksburg, VA (37.22° N, 80.42° W): $\text{El} = 37.474°$, azimuth $= 137.993°$.

More look angles (SPCE 5085, a1) to a GEO satellite:

| Earth station | Sat. longitude | Elevation | Azimuth |
|---|---|---|---|
| Blacksburg, VA (37.22° N, 80.42° W) | 109° W | 37.47° | 137.99° |
| Billings, MT (46.00° N, 109.00° W) | 109° W | 37.07° | 180.00° (due south: same longitude) |
| Los Angeles, CA (34° N, 118° W) | 109° W | 49.31° | 195.81° |
| Rio de Janeiro (22.91° S, 43.17° W), #2.13 | 30° W | 59.33° | 328.99° |
| Santiago, Chile (33.45° S, 70.67° W), #2.13 | 30° W | 31.88° | 302.68° |

Southern-hemisphere stations look *north* (azimuth near 360°), and the farther the station is from the sub-satellite point, the lower the elevation. Low elevation means a longer [[Slant Range]].

Related to satellite-to-ground [[Doppler Effect]] and the [[Orbital Eccentricity]] of non-circular orbits.

Related: [[SPCE 5085]]
