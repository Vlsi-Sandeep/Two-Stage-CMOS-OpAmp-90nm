# Two-Stage Miller-Compensated CMOS Op-Amp | 90 nm

## What I learned

The most useful part of this project was learning how to read gain and phase together. The amplifier achieved **55.65 dB of open-loop gain** at low frequencies. To understand its stability in unity feedback, I had to look further along the Bode plot, at the point where the gain falls to 0 dB.

- **Miller compensation** — I traced how a 2 pF capacitor across the second stage changes the frequency response of the first stage.
- **Current mirrors** — I used transistor dimensions to estimate how a 20 µA reference sets two different branch currents.
- **AC analysis** — I learned to read phase at the unity-gain crossing and relate it to the **73.60° phase margin**.

![Cadence ViVA frequency response with gain in magenta and phase in green](ac-response.webp)

*The magenta trace uses the left axis in dB. The green trace uses the right axis in degrees. The two traces cross each other on the screen because the axes have different scales.*

[Read the project report](CMOS-OpAmp-Report.pdf) · [View the transistor connections](core.cir)

## Design objective

The design uses eight MOSFETs in GPDK90 to amplify a differential input and drive a 2 pF load. The central question was how much phase margin the amplifier would retain after adding a second gain stage. The schematic was built in Cadence Virtuoso and simulated with Spectre.

## Signal path and biasing

```mermaid
flowchart TD
    IN["Differential input"] --> PAIR["NM2 and NM3 · Input pair"]
    REF["20 µA reference and NM4"] --> TAIL["NM5 · Tail current"]
    REF --> SINK["NM7 · Output current sink"]
    TAIL --> PAIR
    PAIR --> VX["VX · First-stage output"]
    LOAD["PM0 and PM1 · Mirror load"] --> VX
    VX --> CS["PM2 · Common-source stage"]
    CS --> OUT["VOUT"]
    SINK --> OUT
    OUT --- CC["C0 · 2 pF Miller capacitor"]
    CC --- VX
    OUT --- CL["C1 · 2 pF load to ground"]
```

![Virtuoso schematic of the two-stage op-amp showing the bias branch, differential input pair and common-source output stage](op-amp.webp)

| Circuit block | How it works |
|---|---|
| NM2 and NM3 | An input voltage difference steers the shared tail current between the two branches. |
| PM0 and PM1 | Diode-connected PM0 sets the gate voltage for PM1. The mirror converts the differential current change into a single-ended signal at VX. |
| NM4, NM5 and NM7 | NM4 sets the bias voltage for the tail transistor NM5 and the second-stage current sink NM7. |
| PM2 and NM7 | PM2 converts a voltage change at VX into a current change. The common drain of PM2 and NM7 provides VOUT. |

## Why the two 2 pF capacitors behave differently

C1 connects VOUT to ground and represents the output load. C0 connects VX to VOUT. Because PM2 inverts the signal, a rise at VX produces a fall at VOUT. The voltage across C0 therefore changes more than the voltage at VX alone.

For an inverting second stage with voltage gain $A_2$, the effective capacitance that C0 presents at VX is approximately

$$
C_{M} \\approx C_0(1+|A_2|).
$$

This larger effective capacitance helps establish a dominant pole at VX. Increasing C0 generally reduces unity-gain bandwidth, which explains the trade-off between stability and speed.

## Transistor sizing and bias currents

| Device | Width (µm) | Length (µm) | W/L |
|---|---:|---:|---:|
| PM0, PM1 | 7 | 0.5 | 14 |
| PM2 | 80 | 0.5 | 160 |
| NM2, NM3 | 3 | 0.5 | 6 |
| NM4, NM5 | 6 | 0.5 | 12 |
| NM7 | 20 | 0.5 | 40 |

NM4 and NM5 have equal dimensions. Under ideal current mirroring, the 20 µA reference produces a 20 µA tail current. With balanced inputs, NM2 and NM3 each carry about 10 µA.

NM7 shares the same gate bias but has a larger width. Its estimated current is

$$
I_{NM7} \\approx I_{REF} \\frac{(W/L)_{NM7}}{(W/L)_{NM4}}
=20\\,\\mu\\mathrm{A} \\times \\frac{40}{12}
\\approx 66.7\\,\\mu\\mathrm{A}.
$$

These hand calculations assume matched devices in saturation and neglect channel-length modulation. The [SPICE reference](core.cir) lists the eight MOSFET connections and dimensions transcribed from the schematic.

## AC simulation results

The logarithmic sweep covered **10 Hz to 1 GHz** at **27 °C**. The reported setup used a 1.8 V supply, 0.9 V input common mode, 20 µA reference current and 30 kΩ bias resistor.

| Quantity | Value | Basis |
|---|---:|---|
| Low-frequency open-loop gain | 55.6538 dB | Spectre AC analysis |
| Linear gain | 606.3 V/V | Calculated from the gain in dB |
| Phase margin | 73.5956° | Cadence calculator |
| Phase at unity gain | −106.4044° | Calculated from the phase margin |

At unity gain, the phase is 73.5956° away from −180°. This is the phase margin for the unity negative-feedback configuration.

The figures describe the nominal schematic simulation. The schematic uses `nmos1v` and `pmos1v` symbols. The reported supply is a simulation condition, not a device voltage rating.

## CMOS layout

![Two-stage CMOS op-amp with basic supply rails and signal routing](routing-concept.png)

*Illustrative routing overlay on the Virtuoso placement. The AC results come from the schematic.*

The upper rail supplies VDD and the lower rail connects to ground. The differential input pair sits below the PMOS current mirror. The two tall devices on the right form the output stage, with VOUT at their common drain.

## Design takeaway

The most useful connection for me was between the schematic and the Bode plot. On the schematic, C0 and C1 have the same value. Following their connections explains why one shapes the first-stage pole while the other loads the output.
