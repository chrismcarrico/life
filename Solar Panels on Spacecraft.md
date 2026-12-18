> Spacecraft operating in the inner Solar System usually rely on the use of power electronics-managed photovoltaic solar panels to derive electricity from sunlight. Outside the orbit of Jupiter, solar radiation is too weak to produce sufficient power within current solar technology and spacecraft mass limitations, so radioisotope thermoelectric generators (RTGs) are instead used as a power source.
>
> Solar panels on spacecraft supply power for two main uses: power to run the sensors, active heating, cooling, and telemetry; and power for electrically powered spacecraft propulsion. Because satellites in orbit spend part of each orbit in Earth's shadow (eclipse), rechargeable batteries store energy to carry the spacecraft through the dark portion of the orbit, and the arrays must be sized to both run the spacecraft and recharge the batteries during sunlight. Array output degrades over the mission due to radiation damage, so designs are specified at beginning of life (BOL) and end of life (EOL).
>
> [Wikipedia](https://en.wikipedia.org/wiki/Solar_panels_on_spacecraft)

## Equations

Electrical power from an array of area $A$ with conversion efficiency $\eta$, in solar flux $S \approx 1.36\text{–}1.39$ kW/m² (near Earth, normal incidence):

$$
P = \eta\, S\, A \qquad\Longleftrightarrow\qquad \eta = \frac{P}{S\,A}
$$

Power budget: what's left for the payload (transponders) after housekeeping/overhead:

$$
P_{t} = P_{avail} - P_{overhead}
$$

Eclipse sizing: in sunlight the array must run the bus *and* recharge the batteries; in darkness the batteries alone carry the load:

$$
P_{array} = P_{load} + P_{charge}, \qquad I = \frac{P}{V}, \qquad C\,[\text{Ah}] = I_{load}\, t_{eclipse}\,[\text{h}]
$$

**Examples** (SPCE 5085):

- a1, #3.2 — two 5 m² arrays producing 4 kW each at BOL (3.6 kW at EOL), $S=1.36$ kW/m²: $\eta_{BOL}=8/(1.36\times10)=0.588$, $\eta_{EOL}=0.529$. If one array fails, $4-1=3$ kW (BOL) or $3.6-1=2.6$ kW (EOL) is left for the 3 kW telecom payload after 1 kW of housekeeping.
- a1, #3.3 — VLEO, 92 min orbit, half in darkness, 2.5 kW load, charging needs $1.25\times$ the load: array must supply $2.5+3.125=5.625$ kW, i.e. $112.5$ A at 50 V. Battery capacity for the 46 min eclipse: $50\text{ A}\times\tfrac{46}{60}\text{ h}\approx 38.3$ Ah.
- final, #5 — $S=1.39$ kW/m², $\eta=25\%$, 10 m²: $P_{avail}=3.475$ kW; with 2 kW overhead, $P_t=1.475$ kW for transponders.

> [!note] Homework mistake (likely)
> a1 #3.3c used the 112.5 A *array* current (which includes battery charging) and got 86.25 Ah. During eclipse the batteries only supply the 2.5 kW load — at 50 V that's 50 A, so ≈ **38.3 Ah** (assuming the battery bus is also 50 V).

> [!note] Sanity check
> The 58.8 % efficiency in a1 #3.2 comes straight from the textbook's numbers but is far above real space solar cells (~15–30 %, as in the final's 25 %).

Related: [[SPCE 5085]]
