# EMG Front-End: Bionic Interface (EESA Winter Task 2026, PS-02)

**Team:** [team name] | **Members:** [names and roll numbers]

## Overview
Analog front-end that amplifies, filters and rectifies EMG signals (100 uV - 2 mV)
and outputs a smooth 0-3.3 V DC envelope that rises with muscle activation.
Entirely simulation-based (LTspice).

## Signal chain
Instrumentation amp -> 20 Hz high-pass -> gain -> 50 Hz twin-T notch -> 500 Hz low-pass
-> gain (AC_OUT, total 500-1500 V/V) -> precision full-wave rectifier -> envelope low-pass
-> clamp (0-3.3 V).

## Repository contents
| Folder | Content |
|---|---|
| `report/` | Mid-evaluation technical report (PDF + LaTeX source) |
| `presentation/` | Mid-evaluation slides |
| `ltspice/` | LTspice schematics, one per stage (open the `.asc` in LTspice and press Run) |
| `Result/` | Screenshots of schematics, waveforms and Bode plots (shown below) |

> GitHub shows `.asc` files as plain text, so each stage below has screenshots of its schematic and simulation result.

## LTspice stages completed
| File | Stage | Details | Analysis |
|---|---|---|---|
| `ltspice/opamp.asc` | Op-amp practice | Basic amplifier circuits (UniversalOpAmp2) | .tran |
| `ltspice/16dec.asc` | Input stage | LT1167 instrumentation amp, R_G = 5.49 kΩ (gain about 10), electrode RC model, 0.5 mV / 150 Hz input | .tran 30m |
| `ltspice/17 dec.asc` | High-pass | Sallen-Key high-pass, 20 Hz (first-order section plus second-order section) | .ac 1 - 1k |
| `ltspice/18 dec2.asc` | Notch | High-pass + twin-T notch (C = 100 nF, R about 31.83 kΩ) + buffer + gain stage (x10) | .ac 1 - 1k |
| `ltspice/19dec.asc` | Low-pass | Gain stage + 4th-order Sallen-Key low-pass, 500 Hz (two sections) | .ac 1 - 10k |
| `ltspice/21dec.asc` | Rectifier | Precision full-wave rectifier, 10 mV / 150 Hz test | .tran 0 30m 0 10u |

## Simulation results

### 1. Instrumentation amplifier (`16dec.asc`)
![Instrumentation amp schematic](Result/01_instrumentation_amp_schematic.png)
![Instrumentation amp waveform](Result/01_instrumentation_amp_waveform.png)

### 2. High-pass filter, 20 Hz (`17 dec.asc`)
![High-pass schematic](Result/02_highpass_schematic.png)
![High-pass Bode plot](Result/02_highpass_bode.png)

### 3. 50 Hz notch (`18 dec2.asc`)
![Notch schematic](Result/03_notch_schematic.png)
![Notch Bode plot](Result/03_notch_bode.png)

### 4. Low-pass filter, 500 Hz (`19dec.asc`)
![Low-pass schematic](Result/04_lowpass_schematic.png)
![Low-pass Bode plot](Result/04_lowpass_bode.png)

### 5. Precision full-wave rectifier (`21dec.asc`)
![Rectifier schematic](Result/05_rectifier_schematic.png)
![Rectifier waveform](Result/05_rectifier_waveform.png)

## Status
- **Done (simulated):** the stages above.
- **Calculated only:** envelope detector, output scaling and clamp, noise and CMRR analysis, bonus circuits.
- **Remaining:** integrate all stages into one schematic, run all 14 tests, add envelope stage and clamp, bonus tasks.

## How to run
Open any `.asc` file from `ltspice/` in LTspice and press Run. The op-amp models used are
LTspice's standard `UniversalOpAmp2` and `LT1167`.
