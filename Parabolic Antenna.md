> A parabolic antenna is an antenna that uses a parabolic reflector, a curved surface with the cross-sectional shape of a parabola, to direct the radio waves. The most common form is shaped like a dish and is popularly called a dish antenna or parabolic dish. The main advantage of a parabolic antenna is that it has high directivity. It functions similarly to a searchlight or flashlight reflector to direct radio waves in a narrow beam, or receive radio waves from one particular direction only.
>
> The gain of a parabolic antenna increases with the square of the aperture diameter in wavelengths, and the beamwidth is inversely proportional to it. The aperture efficiency, typically 55–70 %, accounts for illumination taper, spillover and surface errors.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Parabolic_antenna)

## Equations

Gain of a circular aperture of diameter $D$, area $A=\pi D^2/4$, aperture efficiency $\eta_A$, wavelength $\lambda=c/f$:

$$
G = \eta_A\,\frac{4\pi A}{\lambda^2} = \eta_A\left(\frac{\pi D}{\lambda}\right)^2
\qquad\Longrightarrow\qquad
D = \frac{\lambda}{\pi}\sqrt{\frac{G}{\eta_A}}
$$

3 dB beamwidth (degrees) — rule of thumb, constant 70–75 depending on illumination:

$$
\theta_{3dB} \approx 70\,\frac{\lambda}{D} \quad (\text{or } 75\,\lambda/D)
$$

Gain from beamwidth (approximate, $\theta$ in degrees):

$$
G \approx \frac{33{,}000}{\theta_{3dB}^2}
$$

**Examples** (SPCE 5085):

- a1, #3.4 — DBS-TV dish, $D=0.6$ m, 12.2 GHz ($\lambda=0.02457$ m), $\eta_A=70\%$: $G=4119 = 36.15$ dB; $\theta_{3dB}=70\lambda/D=2.87°$; beamwidth estimate $33000/2.867^2 = 36.04$ dB — close, but less accurate because the 33,000 constant is generic.
- a2, #4.11i — aperture for $G=26$ dB at 11 GHz with $\eta_A=0.55$: $D=\frac{0.02725}{\pi}\sqrt{398.1/0.55}=0.233$ m.
- final, #4 — 1.2 m dish, 65 %, 4.2 GHz: $G=32.58$ dB, $\theta_{3dB}\approx75\lambda/D=4.46°$. With $T_s=75$ K this gives $G/T \approx 13.83$ dB/K, see [[Antenna Gain-to-Noise-Temperature]].

Gain feeds the [[Effective Radiated Power|EIRP]] (transmit) and the [[Link Budget]] (receive).

Related: [[SPCE 5085]]
