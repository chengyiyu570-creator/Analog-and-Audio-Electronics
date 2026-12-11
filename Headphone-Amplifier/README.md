# Headphone Amplifier with Analog EQ

**OPA1612-based analog design · Bass/Treble EQ · USB-C PD · LDO supply · Four-layer PCB target**

**Project Status: Bench testing paused** — The PCB has been fabricated and soldered. December 9-10, 2026 testing added grounded-input noise FFTs, supply/reference checks and a builder-identified floating master-volume terminal. Repair and attenuation verification remain unconfirmed. The earlier below-10 Hz anomaly and repetitive "tack tack" clicking remain unresolved. Full performance verification, PCB stack-up, routing and DRC are undocumented; reported OPA1656 hardware and the archived OPA1622 simulation still require reconciliation.

[Project index](../README.md) · [Design notes](Documentation/Design-Notes.md) · [Component selection](Documentation/Component-Selection.md) · [Test results](Documentation/Test-Results.md)

## 01 — Project Overview

This second-generation analog audio board is intended to provide headphone amplification and adjustable stereo bass/treble control for an STM32-based audio system. The analog EQ adjusts the signal independently of the playback firmware. The OPA1612 design direction is subject to component and model reconciliation before performance claims are made.

The EQ, USB-C power input, regulation, and reference-voltage circuits remain part of this complete project. STM32 playback firmware is outside this project folder.

## 02 — Key Features

| Feature | Scope and current status |
| --- | --- |
| Stereo audio signal path | Input coupling/buffering, tone control, volume control, and headphone output |
| Analog bass/treble EQ | Native EQ schematic and LTspice parameter-sweep circuit included |
| USB-C / PD power | Power-bank PD at 15 V reported in December bench testing; full supply/protection validation pending |
| LDO supply and reference voltage | Wideband 15 V, 12 V and Vref captures added; calibrated audio noise and thermal checks pending |
| Four-layer PCB | Design target; included PCB document requires stack-up, routing, and DRC verification |

## 03 — System Architecture

```mermaid
flowchart LR
    A[External stereo source / planned STM32 DAC] --> B[Input coupling and buffering]
    B --> C[Stereo bass and treble EQ]
    C --> D[Volume control and output buffering]
    D --> E[AC-coupled headphone output]
    P[USB-C / PD and protection] --> R[LDO / analog supply]
    R --> B
    R --> C
    R --> D
    R --> V[Vref buffer and filtering]
    V --> B
    V --> C
```

This is a functional overview, not a substitute for the schematics. Confirm the physical Left_in / Right_in connections, final source/DAC architecture, and reference distribution against the native design. An exported block-diagram image and schematic PDF have not been added.

## 04 — Circuit Design

The native [Altium project](Hardware/Altium/STM32_LowNoise_Amplifier.PrjPcb) includes TOP, EQ, Power, and Vref sheets, the PCB, and local symbol/footprint libraries.

### Audio EQ and Buffers

![Audio EQ schematic](Images/EQ.png)

### Power Supply

![USB-C, protection, and regulation schematic](Images/Power_Supply.png)

### Reference Voltage

![Reference-voltage schematic](Images/Vref.png)

### Output Stage

![Output schematic](Images/Output.png)

See [design notes](Documentation/Design-Notes.md) for signal-path, feedback, bias, and protection review items, and [component selection](Documentation/Component-Selection.md) for unresolved device choices. The images above are schematics; no PCB rendering is used as a cover yet.

## 05 — Simulation Results

| Circuit | Saved setup | Evidence status |
| --- | --- | --- |
| [DAC_Amp.asc](Simulation/LTspice/DAC_Amp.asc) | Active 10 ms transient run; 32-ohm output load; AC sweep and B/T steps commented out | Source available; not rerun during this reorganization |

Custom symbols remain beside the circuits; model files are in [Models](Simulation/LTspice/Models/). Relative model paths have been updated. See [simulation notes](Documentation/simulation.md) for reproduction steps and model limitations.

[Simulation/Results](Simulation/Results/) contains supplied plots, including the [December treble response](Simulation/Results/2026-12-09-10/D04-Treble-Response.jpg). The approximately +6/-6 dB treble plateaus describe transfer response, not measured noise or verified hardware performance.

## 06 — PCB Design

Open [PCB1.PcbDoc](Hardware/Altium/PCB1.PcbDoc) with the project and included [libraries](Hardware/Altium/Libraries/).

The PCB has been fabricated and soldered. The four-layer stack-up, ground and return paths, power distribution, decoupling, component placement, routing, and DRC still require review and documentation. [Images/PCB](Images/PCB/) is reserved for layout and 3D views.

[Hardware/Manufacturing](Hardware/Manufacturing/) contains reserved Gerber and Drill directories. Add the actual BOM, pick-and-place file, and stack-up PDF only when exported and checked for a specific board revision.


### Assembled Board

An incorrect footprint was selected with no solder-mask openings over the pads. To assemble this board, I first used a powered rotary grinding tool to remove the top-side solder mask over the required soldering areas. I immediately tinned the exposed copper to protect it from oxidation, then soldered the components.

![Assembled headphone amplifier, top view](Images/Assembly/Assembled-Board-Top.jpg)

![Assembled headphone amplifier, angled view](Images/Assembly/Assembled-Board-Angled.jpg)
## 07 — Measurements

During output FFT testing, a spectral spike below **10 Hz** was reported, together with a repetitive audible **"tack tack"** sound. The photographs show the output waveform, FFT display, and bench setup using a RIGOL DHO924 oscilloscope. The exact peak frequency, amplitude, and relationship to the audible symptom remain to be established.

![Output waveform and FFT closeup](Measurements/Output-FFT-Closeup.jpg)

![Output FFT bench setup](Measurements/Output-FFT-Bench-Setup.jpg)

These original RIGOL photographs did not record supply voltage, input stimulus, load, control positions, probe configuration, FFT window or raw waveform data.

### December 9-10, 2026 Bench Update

Additional testing used a Keysight DSOX1202G with the input grounded and power-bank USB-C PD at 15 V. The output stage was described by the builder as OPA1656; preceding circuitry uses 12 V and nominal 6 V Vref. A floating volume-potentiometer terminal was identified where Vref should be connected; the volume remained effectively at maximum during noise checks, and repair verification is pending.

Direct and differential FFTs show treble-dependent spectral changes and wideband disturbances on the supply/reference nodes. Audio-band scans show a broad treble-output residual elevation around 2-8 kHz. These observations do not establish the dominant audible-noise source, oscillation, calibrated noise, SNR or resolution of the previous clicking.

![D17 - Treble output minus Vref audio-band FFT](Measurements/2026-12-09-10/D17-Treble-Minus-Vref-Audio-FFT.jpg)

See [Test Results](Documentation/Test-Results.md#december-9-10-2026-bench-test-update) for all 17 new figures, measurement conditions, observations, limitations and proposed follow-up checks. Bench testing is paused; frequency response, THD+N and definitive fault isolation remain pending.

## 08 — Design Challenges & Revisions

Bench testing is paused after the December update. The following items retain unresolved design and verification work.

- Reconcile OPA1612-related design choices and the output-stage device with the BOM and simulation models.
- Resolve final input/DAC architecture and physical connector wiring.
- Check resistor/capacitor part numbers and potentiometer, headphone, and USB-C footprints.
- Verify the PCB stack-up and run electrical validation and DRC.
- Verify the master-volume repair, establish the measurement floor, compare supply sources and check loaded behavior.
- Investigate the earlier low-frequency anomaly and repetitive clicking with synchronized long captures; record reproducible simulation and bench data.

The [design-status record](Documentation/design-status.md) retains historical context. See [IMPORT.md](IMPORT.md) for provenance and the directory reorganization. No Rev1/Rev2 fabrication release is claimed. Use project-scoped commits and publish manufacturing files in a release only after a reproducible production revision is ready.

## Project Structure

```text
Headphone-Amplifier/
├── README.md
├── .gitignore
├── IMPORT.md
├── THIRD_PARTY_NOTICES.md
├── Hardware/
│   ├── Altium/
│   │   ├── STM32_LowNoise_Amplifier.PrjPcb
│   │   ├── TOP.SchDoc / EQ.SchDoc / Power.SchDoc / Vref.SchDoc
│   │   ├── PCB1.PcbDoc
│   │   └── Libraries/           # Schlib1.SchLib, PcbLib1.PcbLib
│   └── Manufacturing/
│       ├── Gerber/              # Reserved
│       └── Drill/               # Reserved
├── Simulation/
│   ├── LTspice/                 # Original circuits and custom symbols
│   │   └── Models/              # Required device models
│   └── Results/                 # Reserved
├── Documentation/
│   ├── Design-Notes.md
│   ├── Component-Selection.md
│   ├── Test-Results.md
│   ├── design-status.md
│   └── simulation.md
├── Images/                     # Existing schematic images retained
│   ├── PCB/                    # Reserved
│   └── Assembly/               # Soldered board photographs
└── Measurements/               # Output FFT and bench setup photographs
```

Reserved directories contain only .gitkeep so Git can retain them. There are no empty PNG, PDF, or CSV files.

## Getting Started

1. Open `Hardware/Altium/STM32_LowNoise_Amplifier.PrjPcb` in Altium Designer. Included document/library paths are project-relative.
2. Open `Simulation/LTspice/DAC_Amp.asc` or `Bass_Treble.asc` in LTspice, keeping the custom symbols and Models directory in place.
3. Follow the [simulation notes](Documentation/simulation.md), confirm model loading, and record any validation issues. This directory reorganization was checked statically, not by running Altium or LTspice.

## Licensing

No open-source license has been selected, so no LICENSE file is fabricated or added. See [third-party notices](THIRD_PARTY_NOTICES.md) for model and library restrictions.
