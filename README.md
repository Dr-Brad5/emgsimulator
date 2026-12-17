# EMG & Nerve Conduction Simulator

An interactive, single-page training simulator for electrodiagnostic medicine.

## Features

**Needle EMG**
- Front and back body figures with about 40 clickable muscles on both sides, plus muscle search
- For each muscle: nerve, roots (main root highlighted), plexus/cord, and a short clinical note
- Live oscilloscope trace at rest, insertion, minimal, moderate and maximal effort, with optional sound
- Simulated motor unit values shown next to normal ranges

**Nerve conduction studies**
- Motor: median, ulnar, radial, peroneal, tibial
- Sensory (antidromic): median, ulnar, radial, sural, superficial peroneal
- Tap stimulation sites to record waveforms; latency, amplitude, distance and conduction velocity are calculated and checked against normal values

**Reference**
- Adult normal values for motor and sensory conduction and for needle EMG

## Running it

It's one self-contained file. Open `index.html` in a browser, or turn on GitHub Pages
(Settings → Pages → deploy from the `main` branch, root folder).

## Notes

For education only. All patient values are simulated and normal, and the waveforms are schematic.
Reference values are commonly cited adult values (Preston & Shapiro); each laboratory should use its own normals.
