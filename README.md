# Project 01 - RC & RLC Passive Bandpass Filters
Design RC and RLC circuits to observe how these two circuits behave as passive band-pass filters

- **Status:** Completed on December 09, 2026
- **Course:** Physics II, St Paul College (Fall 2026)
- **Project team:** M K and Manizha

## Question: "Why do we need a bandpass filter"

Bandpass filter are created to pass only specific desired range of frequencies while rejecting everything outside that band, preventing interference and improving signal quality.

1. Transmitter protection: they limit output bandwidth to the allocated frequency band, preventing stations from interfering with each other.
2. Receiver selectivity: they allow desired signals through while blocking unwanted frequencies that could saturate or damage receivers, or create intermodulation distortion products.
3. Noise reduction: by removing out-of-band noise, they optimize signal-to-noise ratio and sensitivity across applications like radio, medical devices (ECG/EEG), radar, audio systems, and wireless communications (4G/5G).

## Overview

This Physics II project investigated how two passive band-pass filters respond to signals of different frequencies:

- **RC band-pass filter:** two cascaded, unbuffered RC sections: a low-pass section followed by a high-pass section.
- **RLC band-pass filter:** a series of RLC circuit.

- **Method:** We varies the frequency of an AC input, measured input and output voltages, calculated voltage gain, and tested how filtering affected music playback.

## Circuit components

|  Circuit | Components                       |  Output measurement  |
|  ------  | -------------------------------  |  ------------------  |
|  RC      | R1 = R2 = 330 Ω; C1 = C2 = 1 µF  |  Across R2           |
|  RLC     | R1 = 330 Ω; C = 1 µF; L = 47mH   |  Across R            |

## Results

|  Measurement                      |  RC filter           | RLC filter           |
|  ------                           |  -----------         | ------------         |
|  Maximum measured voltage gain    |  ≈ 0.387             | ≈ 0.784              |
|  Measured peak-frequency region   |  400-500 Hz          |  750-780 Hz          |
|  Estimated pass-band              |  ≈ 150 --> 2,170 Hz  |  ≈ 300 --> 2,000 Hz  |
|  Estimated bandwidth              |  2,020 Hz            |  ≈ 1,700 Hz          |

The lower and upper cutoff frequencies are the frequencies where voltage gain drops to 70.7% of the measured peak gain (equivalent to 50% of the maximum power).

These cutoff and bandwidth values are approximate, based on discrete experimental measurement.

Frequencies outside the passband are attenuated, not completely eliminated.

## Main findings

- Both circuits exhibited band-pass behavior.
- The RC filter produced a broader measured response with lower peak gain.
- The RLC filter exhibited a higher peak gain near resonance; inductive and capacitive reactance cancel each other at resonance., thou the winding resistance of inductor affects the overall voltage gain.
- The filters changed the tonal balance of music while leaving the song recognizable.
- Measurements may have been affected by component tolerances, reading fluctuations, and inductor winding resistance. 

## Project files

[View Collected Experimental Data](data-collected_revised.pdf)

[View Final Physics II Poster](poster36x24_major-project_revised.pdf)

## Skills demonstrated

Passive filter design, resonance and reactance, oscilloscope measurements, frequency sweeps, voltage-gain calculations, experimental analysis, and technical communication.

## Project status

**Completed.**

This repository documents the final Physics II project and its results. 

Further **active RC filter** builds and **AM/FM radio** builds will be in separate projects.
