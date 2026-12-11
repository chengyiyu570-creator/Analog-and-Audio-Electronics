# Component Selection

**Project status: Bench testing paused.** The table records component evidence and unresolved checks, including the December 9-10, 2026 builder report.

| Area | Current evidence | Required decision or check |
| --- | --- | --- |
| OPA1612 / OPA161x | User-specified design direction and OPA161x behavioral model | Confirm schematic parts, supply/headroom, and noise requirements; the model does not validate device performance |
| Output stage | Builder reports OPA1656 on the tested board; archived DAC_Amp.asc uses OPA1622; earlier notes also mention OPA1688 | Verify physical markings and as-built netlist; reconcile schematic, BOM, purchasing choice and simulation; loaded stability/noise unverified |
| Tone control | EQ schematic and Bass_Treble simulation | Reconcile values, EQ range, tolerances, and potentiometer footprints |
| USB-C / PD and LDO supply | Power schematic | Confirm device choices, negotiated voltage, dropout, load current, thermal margins, and protection |
| Reference voltage | Vref schematic | Verify bias level, buffering, stability, loading, and noise |
| Connectors and passives | Native design and local libraries | Confirm pinouts, dimensions, manufacturer part numbers, and footprint provenance |

Record selected parts, alternatives, rationale, datasheet revisions, and design checks when confirmed. Add an actual exported BOM under Hardware/Manufacturing when ready.

See [simulation notes](simulation.md) and [third-party notices](../THIRD_PARTY_NOTICES.md) for model limitations.
