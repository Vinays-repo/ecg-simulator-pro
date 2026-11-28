# Clinical 12-Lead ECG Simulator Pro

A clinical-grade, real-time 12-lead Electrocardiogram (ECG) biophysical simulator and cardiac arrhythmia workbench built for biomedical engineering, DSP algorithm validation, and medical device telemetry prototyping.

## Key Features

- **12-Lead Simultaneous Synthesis**: Leads I, II, III, aVR, aVL, aVF, and Precordial V1-V6 with anatomically derived Einthoven and Goldberger lead projection vectors, plus a full-width Lead II Rhythm Strip.
- **Biophysical PQRST Engine**: Gaussian-sum dynamical cardiac waveform synthesizer (inspired by McSharry et al. IEEE TBME) with configurable Heart Rate (20-240 BPM), PR Interval, QRS Duration, QT Interval (with Bazett QTc calculation), ST-segment elevation/depression, and respiratory sinus arrhythmia.
- **12 Cardiac Rhythms & Pathologies**:
  - Normal Sinus Rhythm (NSR)
  - Sinus Bradycardia & Sinus Tachycardia
  - Atrial Fibrillation (irregularly irregular R-R + fibrillatory f-waves)
  - Atrial Flutter (300 BPM sawtooth F-waves with 4:1 AV conduction)
  - Ventricular Tachycardia (Monomorphic VT, wide QRS)
  - Ventricular Fibrillation (chaotic polymorphic ventricular activity)
  - First-Degree AV Block & Third-Degree Complete Heart Block (AV dissociation)
  - Premature Ventricular Contractions (PVCs / Bigeminy)
  - Acute Anterior/Inferior ST-Elevation Myocardial Infarction (STEMI)
  - Demand Ventricular Pacemaker (VVI pacing spikes + wide paced QRS)
- **Real-Time DSP & Signal Integrity**:
  - Live **Pan-Tompkins QRS Detection** with R-peak markers and real-time Heart Rate / HRV metrics (SDNN, RMSSD, pNN50, QTc).
  - Controlled artifact injection: 60 Hz Powerline Interference, Baseline Wander (0.25 Hz respiratory drift), and Muscle EMG Noise.
  - Toggleable Diagnostic (0.05-150 Hz) vs Monitor (0.5-40 Hz) DSP filtering + 60 Hz Notch Filter.
- **Clinical Controls & Interventions**:
  - Paper sweep speed: 12.5, 25, and 50 mm/s on calibrated 1 mm / 5 mm ECG grid paper.
  - Vertical gain: 5, 10, and 20 mm/mV with 1 mV calibration pulse.
  - Interactive Time/Voltage Calipers (`dt` in ms, equivalent BPM, `dV` in mV).
  - Biphasic Defibrillator (50-360 J) & Synchronized Cardioversion simulation.
  - Export captured 12-lead waveform snapshots as CSV or JSON.

## Quick Start

Open `index.html` directly in any modern browser (zero external dependencies, 100% client-side HTML5 Canvas + Web DSP).

## Architecture & Review

Reviewed and audited through the VAV Metacognition Team and Drosophila Whole-Brain Connectome Neural Processor (FlyWire 139,255-neuron architecture) with 100% zero-em-dash compliance.

## License

MIT License. Copyright (c) 2026 Vinay Kavalipurapu.
