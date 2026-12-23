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
- A patient panel (age, sex, height, weight, presets) is shared by both modes. In needle EMG, age scales motor unit amplitude and duration; in nerve conduction, normal limits follow the matching age, sex, height and BMI rows of the AANEM reference chart

**Reference**
- Adult normal values for motor and sensory conduction (AANEM, stratified by age, sex, height and BMI) and for needle EMG

## Running it

It's one self-contained file. Open `index.html` in a browser, or turn on GitHub Pages
(Settings → Pages → deploy from the `main` branch, root folder).

## Notes

For education only. All patient values are simulated and normal, and the waveforms are schematic.
Nerve conduction limits come from the AANEM Normative Data Task Force chart (Chen et al., Muscle & Nerve 2016;54:371–377). Studies and measures not in that chart (radial motor, superficial peroneal, sensory velocities, F-waves) use Preston & Shapiro values. Each laboratory should use its own normals.
