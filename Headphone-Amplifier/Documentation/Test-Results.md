# Test Results

**Project status: Bench testing paused.** Assembled-board photographs, the original output FFT photographs, and a December 9-10, 2026 bench-test update are available. The earlier closure record is retained below. Additional noise and supply/reference checks have been recorded; the low-frequency anomaly, repetitive clicking, and definitive fault isolation remain unresolved.

The table below records current validation coverage. The original closure record did not include the later December bench checks.

| Check | Required record | Status |
| --- | --- | --- |
| Altium validation and PCB DRC | Tool version, revision, settings, messages, unresolved exceptions | Not recorded at closure |
| LTspice AC / transient runs | Circuit revision, models, stimulus, load, axes, traces | Rerun not recorded at closure |
| Frequency response and EQ range | Source amplitude, control positions, load, sweep | Not measured |
| Output and clipping | Supply voltage, load, waveform, clipping criterion | Not measured |
| Noise | Bandwidth, weighting, input termination, gain, load, instrument floor | Grounded-input direct and differential FFT photographs added; calibrated integrated audio noise and SNR pending |
| Distortion | Frequency, output level, load, bandwidth, instrument capability | Not measured |
| Supply and protection | PD behavior, startup/shutdown, ripple, load, temperature, protection response | Power-bank PD at 15 V reported; 15 V, 12 V and Vref wideband photographs added; protection, thermal and startup/shutdown checks pending |

## Output FFT and Audible Clicking

Four photographs were added to the project on 2026-11-29. The measurement and assembly dates and the board revision were not supplied.

During output FFT testing, the builder reported an abnormal spectral spike below **10 Hz** and a repetitive audible **"tack tack"** sound. The instrument shown is a **RIGOL DHO924**, with CH1 and FFT(CH1) displayed.

![Output waveform and FFT closeup](../Measurements/Output-FFT-Closeup.jpg)

![Output FFT bench setup](../Measurements/Output-FFT-Bench-Setup.jpg)

The exact peak frequency and amplitude have not been extracted. The supplied photographs provide limited detail in the region below 10 Hz. The cause of the spectral anomaly and its relationship to the audible clicking remain unresolved.

The associated supply voltage, input stimulus, load, EQ and volume settings, probe attenuation/coupling, FFT window and record configuration, and raw waveform data were not recorded at project closure.

## December 9-10, 2026 Bench-Test Update

The builder supplied an additional test record with 16 bench photographs and one LTspice response plot. This session adds diagnostic evidence to the earlier closure record; it is not a completed acceptance test. Testing was paused by the builder. The previously reported below-10 Hz anomaly and repetitive clicking were neither conclusively reproduced nor explained in this session.

The source is Appendix D, pages 39-51 of `Headphone-Amplifier-Debug-and-Test-Updated.pdf`. Figure numbers D01-D17 below retain the source identifiers. The image files were extracted from the PDF without resizing or retouching. The board revision, physical device markings, as-built netlist, raw waveforms and complete load conditions were not independently verified.

### Operating Points, Supply and Master Volume

The builder reported stable DC operating points before audio testing, but numerical values were not supplied. A battery power bank negotiated USB-C PD to **15 V**. The output buffer uses the protected 15 V rail; the preceding circuitry uses the regulated **12 V** rail and nominal **6 V Vref**. The installed output stage was described by the builder as **OPA1656**. The archived `DAC_Amp.asc` uses an OPA1622 model; that model does not establish the performance of the reported installed device.

The builder identified a floating fixed terminal on the master-volume potentiometer where the intended connection was Vref. The archived output schematic shows each gang as a divider with EQ signal at one end, 6 V Vref at the other, and the wiper feeding the non-inverting input of the output follower:

```text
Vwiper = Vref + a * (Vsignal - Vref),  0 <= a <= 1
```

With the Vref end open, the wiper substantially behaves as a series resistor into a high-impedance input, so little attenuation is expected. This provides a plausible explanation for ineffective volume control. Repair and verification of both stereo gangs remain unconfirmed; the volume was still effectively at maximum during the noise checks. The intended return is **Vref, not 0 V GND**. The proposed repair requires power-off continuity and footprint checks, followed by DC-bias and attenuation verification before headphone use.

### Equipment and Measurement Conditions

| Item | Recorded condition or limitation |
| --- | --- |
| Instrument | Keysight DSOX1202G, rated 70 MHz / 2 GSa/s; later acquisition shown as Normal, 10 MSa/s |
| Input and probes | Grounded input reported; CH1/CH2 indicated 1:1; later captures AC coupled |
| Probe grounds and load | Grounding method, instrument floor and headphone/dummy-load condition unrecorded |
| Wideband FFT | Typical span 313 kHz, center 156 kHz, timebase 10 ms/div, vertical scale 20 dB/div; offset varies between groups |
| Audio-band FFT | Span 20 kHz, center 10 kHz, Hanning window, resolution 9.54 Hz, 50 dB/div, offset -88.92 dBV |
| Absolute noise | FFT display offsets are not measured noise levels; no calibrated integrated noise or SNR result |

### Initial Grounded-Input Output - D01

With the input grounded, a small periodic waveform/envelope was observed. CH1 is DC coupled; the displayed timebase is **5 ns/div** and FFT span **6.40 GHz**. That display span exceeds the instrument's nominal 70 MHz analog bandwidth and is unsuitable for diagnosing audible noise or the earlier below-10 Hz clicking. No verified frequency or calibrated amplitude is extracted from this capture.

![D01 - Initial grounded-input output waveform and FFT](../Measurements/2026-12-09-10/D01-Initial-Grounded-Input-Output.jpg)

### Treble Cut and Boost - D02-D03

At the treble attenuation end, the yellow trace has a smaller noise envelope. At the opposite/boost end, the envelope grows and a broad feature appears near approximately **100-120 kHz**. Both captures show upper-band structure at roughly **250-290 kHz**. They use the same displayed wideband FFT span and vertical scale: 313 kHz span, 156 kHz center, 20 dB/div.

The treble position changes the output spectrum. This is consistent with a change of signal or noise gain, but does not identify the originating noise source. The prominent features are predominantly ultrasonic; their audible effect is unproven.

![D02 - Output FFT with treble at attenuation end](../Measurements/2026-12-09-10/D02-Treble-Cut-Output-FFT.jpg)

![D03 - Output FFT with treble at boost end](../Measurements/2026-12-09-10/D03-Treble-Boost-Output-FFT.jpg)

### Supplied Treble Simulation - D04

The supplied LTspice AC transfer plot shows solid magnitude curves approaching approximately **+6 dB and -6 dB** at the upper plateau, with the transition beginning in the kilohertz region. Dotted phase curves use the right-hand axis. The approximately 12 dB span between the extremes corresponds to about **4x amplitude** for a component injected before that transfer path.

This is a transfer response, not a noise measurement. Noise generated inside or after the EQ follows different transfer functions. The archived behavioral model is not validated for noise; no new simulation run is claimed by this documentation update.

![D04 - Supplied LTspice treble magnitude and phase response](../Simulation/Results/2026-12-09-10/D04-Treble-Response.jpg)

### Supply and Reference Checks - D05-D07

| Figure | Measurement | Observation and limitation |
| --- | --- | --- |
| D05 | Protected 15 V output-buffer supply | CH1 AC coupled at 20 mV/div; bandwidth-limit box appears unchecked. Visibly larger envelope than the subsequent 12 V and Vref captures; approximately 80-100 mV peak-to-peak by rough grid inspection |
| D06 | Nominal 6 V Vref relative to board GND | AC coupling, 20 mV/div; approximate displayed envelope 30-35 mVpp by eye, with broad FFT features |
| D07 | Regulated 12 V relative to board GND | AC coupling, 20 mV/div; approximate displayed envelope 35-45 mVpp by eye, with repeated spikes and broad FFT structure |

These values are rough wideband screen readings, not instrument-corrected ripple or audio-band RMS measurements. A switching converter in the power bank is a plausible disturbance source even when battery-powered. Probe pickup, actual rail ripple and load dependence have not been separated.

Vref is a signal bias whose disturbance can enter the signal path directly. The archived reference schematic uses a 10k/10k divider, 47 uF filter, OPA197 buffer, 10-ohm isolation resistor and 100 nF / 10 uF output capacitors.

![D05 - Protected 15 V supply ripple and FFT](../Measurements/2026-12-09-10/D05-Protected-15V-Ripple.jpg)

![D06 - Nominal 6 V reference ripple and FFT](../Measurements/2026-12-09-10/D06-Vref-Ripple.jpg)

![D07 - Regulated 12 V supply ripple and FFT](../Measurements/2026-12-09-10/D07-Regulated-12V-Ripple.jpg)

### Output and Reference in the Time Domain - D08-D09

D08 shows CH1 output in yellow and CH2 Vref in green, both AC coupled at **20 mV/div**. Broad disturbance is visible on both nodes. D09 displays **CH1 - CH2**: CH1 is 20 mV/div, CH2 is 23 mV/div, and math is 20 mV/div. The residual is not zero.

Subtracting simultaneously sampled waveforms can cancel coherent, equal-amplitude components. Unequal-gain or phase-shifted components remain, and both instrument channels contribute noise. The visual residual alone does not quantify Vref's contribution.

![D08 - Output and Vref dual-channel capture](../Measurements/2026-12-09-10/D08-Output-and-Vref.jpg)

![D09 - Output minus Vref time-domain residual](../Measurements/2026-12-09-10/D09-Output-Minus-Vref-Waveform.jpg)

### Wideband Differential FFT - D10-D15

The difference FFT is the spectrum of a time-domain subtraction, not subtraction of two dBV plots. Where noted below, CH2 remaining on Vref is inferred from the stated test sequence rather than independently verified from the photograph.

| Figure | Measurement | Recorded observation |
| --- | --- | --- |
| D10 | FFT(output - Vref) | Math shows FFT(Ch1 - Ch2); 313 kHz span, 156 kHz center, 20 dB/div, -88 dBV offset. Broad residual structure and a narrow feature around 70 kHz |
| D11 | FFT(input buffer - Vref) | Comparatively flat spectrum; assumes CH2 remained on Vref. Useful comparison, not the absolute noise floor of the buffer or oscilloscope |
| D12 | FFT(treble output - Vref) | More structure at the low-frequency edge and broad elevated content roughly around 100-180 kHz; CH2 assumed to be Vref |
| D13 | FFT(OPA1656 output - Vref) | Broadly similar shape to the treble residual; CH2 assumed to be Vref |
| D14 | FFT(OPA1656 input/output difference) | Relatively flat residual with no prominent additional peak apparent; polarity does not affect magnitude FFT |
| D15 | FFT(12 V - 6 V Vref) | Elevated at the low-frequency edge and comparatively flat over the remainder of the displayed 313 kHz span |

Spectral structure is already visible at the treble output. This prioritizes the EQ, input/reference coupling and measurement setup for further investigation; the final buffer is not demonstrated to be the primary additional contributor.

For a unity-gain buffer, the input/output subtraction is a useful residual check, but does not establish zero noise, absolute output noise, loaded stability or suitability for 32-ohm operation. Similarly, 12 V - Vref is not a PSRR or reference-tracking measurement: the actual frequency-dependent reference transfer must be considered rather than assuming unity subtraction.

![D10 - Output minus Vref wideband FFT](../Measurements/2026-12-09-10/D10-Output-Minus-Vref-FFT.jpg)

![D11 - Input buffer minus Vref wideband FFT](../Measurements/2026-12-09-10/D11-Input-Buffer-Minus-Vref-FFT.jpg)

![D12 - Treble output minus Vref wideband FFT](../Measurements/2026-12-09-10/D12-Treble-Minus-Vref-Wideband-FFT.jpg)

![D13 - OPA1656 output minus Vref wideband FFT](../Measurements/2026-12-09-10/D13-OPA1656-Output-Minus-Vref-FFT.jpg)

![D14 - OPA1656 input/output difference FFT](../Measurements/2026-12-09-10/D14-OPA1656-Input-Output-Difference-FFT.jpg)

![D15 - 12 V minus Vref FFT](../Measurements/2026-12-09-10/D15-12V-Minus-Vref-FFT.jpg)

### Audio-Band Differential FFT - D16-D17

Both captures use a **0-20 kHz** display, Hanning window, **9.54 Hz** resolution, **50 dB/div**, and **-88.92 dBV** offset. D16, bass output - Vref, is fairly flat across most of the audio band. D17, treble output - Vref, shows a broad elevation roughly from **2 to 8 kHz** relative to the higher-frequency portion of that trace. No dominant narrow tone is obvious in either photograph.

The treble residual shows an audible-band shape change. The coarse vertical scale, AC coupling, absent instrument baseline and non-integrated FFT bins prevent a reliable absolute audio-noise or SNR claim.

![D16 - Bass output minus Vref audio-band FFT](../Measurements/2026-12-09-10/D16-Bass-Minus-Vref-Audio-FFT.jpg)

![D17 - Treble output minus Vref audio-band FFT](../Measurements/2026-12-09-10/D17-Treble-Minus-Vref-Audio-FFT.jpg)

### Findings and Remaining Validation

| Finding | Evidence and current status |
| --- | --- |
| Floating volume terminal | Builder-identified wiring fault; archived schematic supports the intended Vref connection. Functional repair not verified |
| Treble position changes the spectrum | Observed in direct output and staged FFT captures. Does not establish oscillation or identify the originating device |
| Supply/reference disturbance | Wideband structure visible on 15 V, 12 V and Vref. Cause and coupling path unconfirmed |
| OPA1656 input/output residual | No distinct extra peak apparent. Absolute noise, loaded stability and 32-ohm suitability unverified |
| Repetitive clicking | Earlier unresolved observation remains open; no synchronized low-frequency capture links it to rails or DAC timing |

The following are proposed follow-up checks, **not completed measurements**:

1. Correct both volume-divider return connections, verify the wipers and DC bias, then apply a small 1 kHz sine and measure attenuation at several knob positions.
2. With the source disconnected and power applied, short the probe tips to the same **0 V board GND** point and record individual-channel and subtraction instrument floors. Use short probe grounds, never the 6 V reference as oscilloscope ground. Match gains, coupling, acquisition and FFT settings. Compare full/limited bandwidth and vary the timebase to distinguish aliases.
3. Compare power-bank PD with a known-clean, current-limited 15 V bench source at a suitable board input. Disconnect PD to avoid backfeed. Record 15 V, 12 V, Vref and headphone output under the same load and settings.
4. Connect a 32-33 ohm dummy load to the AC-coupled output. Check DC safety and loaded stability; measure output-to-GND RMS in a defined 20 Hz-20 kHz bandwidth using calibrated instrumentation. Record input termination, gain, volume and EQ positions. Derive SNR from measured unclipped signal and noise.
5. Investigate clicks with a long DC-coupled or suitably low-cutoff capture of at least 10 s and appropriate offset. Compare with rail droop and source playback timing; establish reproducibility before assigning a cause.

Frequency response, THD+N, calibrated audio noise, SNR and definitive fault isolation remain pending. The original closure statements describe the earlier record; this section records the subsequent session only.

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
