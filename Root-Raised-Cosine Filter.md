> In signal processing, a root-raised-cosine filter (RRC), sometimes known as a square-root-raised-cosine filter (SRRC), is frequently used as the transmit and receive pulse shaping filter in a digital communication system to perform matched filtering. This helps constrain the occupied bandwidth of the waveform without introducing intersymbol interference (ISI). The combined response of two such filters is that of the raised-cosine filter. It obtains its name from the fact that its frequency response, H_rrc(f), is the square root of the frequency response of the raised-cosine filter, H_rc(f): H_rc(f) = H_rrc(f) · H_rrc(f).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Root-raised-cosine_filter)

## Equations

$$
H_{rc}(f) = H_{rrc}(f) \cdot H_{rrc}(f)
$$

With matched SRRC filters at both transmit and receive, the end-to-end response is a raised-cosine filter, giving an occupied RF bandwidth (symbol rate $R_s$, rolloff $\alpha$):

$$
B = R_s(1 + \alpha)
$$

which spans $\pm B/2$ about the carrier frequency $f_c$:

$$
f_c - \frac{B}{2} \le f_{RF} \le f_c + \frac{B}{2}
$$

**Example** (SPCE 5085, a3, #4) — $R_s = 20$ Msps, $\alpha = 0.20$: $B = 24$ MHz. See [[Phase-Shift Keying]].

Related: [[SPCE 5085]]
