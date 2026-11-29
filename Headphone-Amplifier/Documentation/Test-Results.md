# Test Results

**Project status: Completed.** Assembled-board photographs and output FFT bench photographs are available. The project ended with a low-frequency anomaly and repetitive clicking unresolved.

The table below records validation coverage at project closure.

| Check | Required record | Status |
| --- | --- | --- |
| Altium validation and PCB DRC | Tool version, revision, settings, messages, unresolved exceptions | Not recorded at closure |
| LTspice AC / transient runs | Circuit revision, models, stimulus, load, axes, traces | Rerun not recorded at closure |
| Frequency response and EQ range | Source amplitude, control positions, load, sweep | Not measured |
| Output and clipping | Supply voltage, load, waveform, clipping criterion | Not measured |
| Noise | Bandwidth, weighting, input termination, gain, load, instrument floor | Not measured |
| Distortion | Frequency, output level, load, bandwidth, instrument capability | Not measured |
| Supply and protection | PD behavior, startup/shutdown, ripple, load, temperature, protection response | Not measured |

## Output FFT and Audible Clicking

Four photographs were added to the project on 2026-11-29. The measurement and assembly dates and the board revision were not supplied.

During output FFT testing, the builder reported an abnormal spectral spike below **10 Hz** and a repetitive audible **"tack tack"** sound. The instrument shown is a **RIGOL DHO924**, with CH1 and FFT(CH1) displayed.

![Output waveform and FFT closeup](../Measurements/Output-FFT-Closeup.jpg)

![Output FFT bench setup](../Measurements/Output-FFT-Bench-Setup.jpg)

The exact peak frequency and amplitude have not been extracted. The supplied photographs provide limited detail in the region below 10 Hz. The cause of the spectral anomaly and its relationship to the audible clicking remain unresolved.

The associated supply voltage, input stimulus, load, EQ and volume settings, probe attenuation/coupling, FFT window and record configuration, and raw waveform data were not recorded at project closure.

## Assembled Hardware

An incorrect footprint was selected with no solder-mask openings over the pads. To assemble this board, I first used a powered rotary grinding tool to remove the top-side solder mask over the required soldering areas. I immediately tinned the exposed copper to protect it from oxidation, then soldered the components.

The builder supplied two photographs of the soldered board.

![Assembled board, top view](../Images/Assembly/Assembled-Board-Top.jpg)

![Assembled board, angled view](../Images/Assembly/Assembled-Board-Angled.jpg)
## Evidence Locations

- [Simulation/Results](../Simulation/Results/): exported simulation plots.
- [Measurements](../Measurements/): instrument data and measurement metadata.
- [Images/PCB](../Images/PCB/): board views.
- [Images/Assembly](../Images/Assembly/): real board photos.
- [Hardware/Manufacturing](../Hardware/Manufacturing/): reviewed fabrication outputs.

For each result, record the date, hardware revision, software/tool version where applicable, equipment, procedure, units, and limitations. Use descriptive filenames with revision and test conditions.
