> The Doppler effect (also Doppler shift) is the change in the frequency or, equivalently, the period of a wave in relation to an observer who is moving relative to the source of the wave. It is named after the physicist Christian Doppler, who described the phenomenon in 1842. A common example of Doppler shift is the change of pitch heard when a vehicle approaches and recedes from an observer. Compared to the emitted sound, the received sound has a higher pitch during the approach, identical at the instant of passing by, and lower pitch during the recession.
>
> When the source of the sound wave is moving towards the observer, each successive cycle of the wave is emitted from a position closer to the observer than the previous cycle. Hence, from the observer's perspective, the period or time between cycles is reduced, meaning the frequency is increased. Conversely, if the source of the sound wave is moving away from the observer, each cycle of the wave is emitted from a position farther from the observer than the previous cycle, so the period or time between successive cycles is increased, thus reducing the frequency.
>
> For waves propagating in vacuum, as is possible for electromagnetic waves or gravitational waves, only the relative velocity between the observer and the source needs to be considered. For waves that propagate in a medium, such as sound waves, the velocity of the observer and of the source are relative to the medium in which the waves are transmitted. The total Doppler effect in such cases may therefore result from motion of the source, motion of the observer, motion of the medium, or any combination thereof.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Doppler_effect)

## Equations

Orbital (circular) velocity of a satellite at altitude $h$ above a body with gravitational parameter $\mu = GM$:

$$
v = \sqrt{\frac{\mu}{R_e + h}}
$$

Doppler shift observed at a ground station, for a satellite at elevation angle $\text{El}$:

$$
f_d = \frac{v\, R_e\, f \cos(\text{El})}{c\,(R_e + h)}
$$

At nadir ($\text{El} = 90°$), $\cos(\text{El}) = 0$ so $f_d \to 0$; the shift is largest near the horizon.

**Example** (SPCE 5085, final, #1.v) — LEO at $h=600$ km, $f=30$ GHz: $f_d \approx 0$ Hz at nadir, $f_d = 680.58$ kHz at 10° elevation.

**Doppler vs. elevation** (SPCE 5085, a3, #2) — LEO at $h=1000$ km, L-band 1.5 GHz, observation angle 10°–170°. Values from the formula above ($R_e=6371$ km):

| El | 10° | 30° | 60° | 90° | 120° | 170° |
|---|---|---|---|---|---|---|
| $f_d$ (kHz) | +31.3 | +27.5 | +15.9 | 0 | −15.9 | −31.3 |

Positive when approaching (rising), zero overhead, negative when receding.

**Doppler vs. altitude** (SPCE 5085, a4, #3) — maximum shift (at the horizon, $El\to0°$) for L (1.25 GHz), X (11 GHz) and Ku (16.5 GHz):

| Altitude | 1.25 GHz | 11 GHz | 16.5 GHz |
|---|---|---|---|
| 1,000 km | 26.5 kHz | 233 kHz | 350 kHz |
| 10,000 km | 8.0 kHz | 70.5 kHz | 106 kHz |
| 20,000 km | 3.9 kHz | 34.5 kHz | 51.7 kHz |

The shift scales linearly with carrier frequency and falls off with altitude, because $v$ drops and the geometry factor $R_e/(R_e+h)$ shrinks.

Related: [[Slant Range]], [[SPCE 5085]]
