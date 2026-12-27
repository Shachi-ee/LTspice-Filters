# EMG Front-End: Bionic Interface (EESA Winter Task 2026, PS-02)

**Team:** B7 | **Members:** Tanay Arora  •  Shachi Shah  •  Siddharth Sharma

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
| `ltspice/` | LTspice schematics, one per stage (open the `.asc` and press Run) |
| `results/` | Simulation screenshots (waveforms, Bode plots) |

## LTspice stages completed
| File | Stage | Details | Analysis |
|---|---|---|---|
| `ltspice/00_opamp_basics.asc` | Op-amp practice | Basic amplifier circuits (UniversalOpAmp2) | .tran |
| `ltspice/01_instrumentation_amp.asc` | Input stage | LT1167 instrumentation amp, R_G = 5.49 kΩ (gain about 10), electrode RC model, 0.5 mV / 150 Hz input | .tran 30m |
| `ltspice/02_highpass_20Hz.asc` | High-pass | Sallen-Key high-pass, 20 Hz (first-order section plus second-order section) | .ac 1 - 1k |
| `ltspice/03_highpass_notch_gain.asc` | Notch | High-pass + twin-T notch (C = 100 nF, R ≈ 31.83 kΩ) + buffer + gain stage (×10) | .ac 1 - 1k |
| `ltspice/04_gain_lowpass.asc` | Low-pass | Gain stage + 4th-order Sallen-Key low-pass, 500 Hz (two sections) | .ac 1 - 10k |
| `ltspice/05_precision_rectifier.asc` | Rectifier | Precision full-wave rectifier, 10 mV / 150 Hz test | .tran 0 30m 0 10u |

## Status
- **Done (simulated):** the stages above.
- **Calculated only:** envelope detector, output scaling and clamp, noise and CMRR analysis, bonus circuits.
- **Remaining:** integrate all stages into one schematic, run all 14 tests, add envelope stage and clamp, bonus tasks.

## How to run
Open any `.asc` file in LTspice and press Run. The op-amp models used are LTspice's standard
`UniversalOpAmp2` and `LT1167`.
