# ZTC

# ZTC Current Source: Bandgap Reference to 5 µA (GF180MCU, LTspice)

A zero-temperature-coefficient (ZTC) 5 µA current reference designed in LTspice using the
GlobalFoundries **GF180MCU** device models. A bandgap reference produces a stable
V<sub>BG</sub> ≈ 1.2 V, and a differential-amplifier V-to-I converter turns it into a
temperature-stable reference current.

## Architecture

```
VDD ──► Start-up circuit ──► Bandgap core (PTAT + CTAT) ──► V_BG ≈ 1.2 V
                                   │                              │
                              PTAT bias current                   ▼
                                   └──────► Differential amp V-to-I converter ──► I_REF = 5 µA
```

- **Bandgap core:** BJT-based. The PTAT (ΔV<sub>BE</sub>) and CTAT (V<sub>BE</sub>) terms cancel to give a flat V<sub>BG</sub>.
- **Start-up circuit:** keeps the bandgap out of its zero-current state at power-up.
- **V-to-I converter:** the amplifier forces V<sub>BG</sub> across a resistor to set I<sub>REF</sub>. It's biased by the bandgap's PTAT current.

## Results

| Parameter | Value |
|---|---|
| Output current I<sub>REF</sub> | 5 µA ± __ nA |
| Temperature coefficient | __ ppm/°C (−40 °C to 125 °C) |
| V<sub>BG</sub> | ≈ 1.2 V, within __ mV across the temperature sweep |
| Supply | 5 V ± 10% |
| Total supply current | __ µA |
| Start-up / settling | < __ µs (0 → 5 V ramp in 10 µs) |

## Simulations

1. **DC operating point:** device sizing (W/L, BJT multiplier m) and the bias of every transistor.
2. **Temperature sweep:** −40 °C to 125 °C in 5 °C steps, tracking V<sub>BG</sub> and I<sub>REF</sub>.
3. **Transient start-up:** supply ramped 0 → 5 V in 10 µs at −40 °C, 27 °C and 125 °C, run until V<sub>BG</sub>, I<sub>REF</sub> and supply current settle.

## Repository layout

```
├── schematics/   # LTspice .asc files (bandgap, start-up, V-to-I, top level)
├── sims/         # DC, temperature-sweep and transient testbenches + logs
├── plots/        # V_BG / I_REF vs temperature, start-up waveforms
└── report/       # Project report (PDF)
```

## How to run

1. Install [LTspice](https://www.analog.com/ltspice) and the GF180MCU model files.
2. Open `sims/<testbench>.asc` and check the `.lib` / `.include` paths point at your GF180MCU models.
3. Run the simulation. Plots and `.log` files are written next to the testbench.

## Tools

LTspice · GlobalFoundries GF180MCU PDK models

---
*EE3002 course project, Fall 2026.*
