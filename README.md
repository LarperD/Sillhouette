
<div align="center">
<img width="590" height="126" alt="banner" src="https://github.com/user-attachments/assets/0031c4d4-2d80-4fa1-b235-ed41460052f8" />


<br>

CALM THE ##CK DOWN BRO !?

<sub>React + Vite · Capacitor [ art by <a href="https://ascii.rest">ascii.rest</a></sub> ]

</div>

<br>

> **Not a medical device.** Sillhouette is a relaxation aid only. It does not diagnose or treat panic disorder or any other condition. If you feel dizzy, light-headed, or short of breath, stop and breathe normally. If you have chest pain or serious difficulty breathing, seek medical help (in Thailand: 1669).

## Contents

[Features](#features) · [How measurement works](#how-the-measurement-works) · [Getting started](#getting-started) · [Android](#build-an-android-app-capacitor) · [Structure](#project-structure) · [Research](#research-behind-the-design) · [Credits](#credits)


## How the measurement works

All signal processing is in [`src/dsp.js`](src/dsp.js) as pure functions (no React or DOM), so it can be tested in Node.

1. Raw `devicemotion` samples (~60 Hz, irregular) are block-averaged into uniform bins.
2. A zero-phase Butterworth band-pass keeps only breathing-range frequencies.
3. The signal is split along and across gravity. Tilt axes carry breathing, and the gravity axis carries heartbeat and vibration.
4. The best axis is chosen (PCA plus each tilt axis).
5. The rate is estimated two ways, by spectral peak and by cycle counting, and **only shown when the two agree**.
6. Motion, weak signal and data gaps are detected, and the app says "signal not clear yet" instead of guessing.

Design notes and limitations are in [`docs/EVIDENCE.md`](docs/EVIDENCE.md) (Thai).


## Research behind the design

Sillhouette's pacing, wording and measurement approach draw on published work. These researchers' studies informed the design, but **they did not review, endorse, or take part in this project**, and none of their results should be read as a claim that this app works.

| Researchers | Work | How it informs the app |
|---|---|---|
| **Robin Shao, Idy S. C. Man, Tatia M. C. Lee** | [The Effect of Slow-Paced Breathing on Cardiovascular and Emotion Functions: A Meta-Analysis and Systematic Review](https://doi.org/10.1007/s12671-023-02294-2). *Mindfulness* 15, 1-18 (2024). 31 studies, n = 1,133, non-clinical populations. | Basis for pacing near 6 breaths/min. It found short-term reductions in systolic blood pressure and increases in heart rate variability, but only a modest, marginal effect on negative emotion (perceived stress), and long-term efficacy was not established. |
| **Guy William Fincham, Clara Strauss, Jesus Montero-Marin, Kate Cavanagh** | [Effect of breathwork on stress and mental health: A meta-analysis of randomised-controlled trials](https://doi.org/10.1038/s41598-022-27247-y). *Scientific Reports* 13, 432 (2023). 12 RCTs for stress, n = 785. | Small-to-medium reduction in self-reported stress (g = -0.35), from trials with moderate risk of bias. The authors advise cautious interpretation, so the app makes no treatment claims. |
| **Alicia E. Meuret, Frank H. Wilhelm, Thomas Ritz, Walton T. Roth** | [Feedback of end-tidal pCO2 as a therapeutic approach for panic disorder](https://pmc.ncbi.nlm.nih.gov/articles/PMC2890048) (PMC2890048). | Capnometry-assisted breathing training for panic disorder raises CO2 rather than encouraging deep breaths. This is why the cue stresses slow, *light* breathing and why the app tells you to stop and breathe normally if you feel unwell. |
| **Sunyoung Kim, Eileen Wollburg, Walton T. Roth** | [Opposing breathing therapies for panic disorder: a randomized controlled trial of lowering vs raising end-tidal PCO2](https://doi.org/10.4088/JCP.11m07068). *J Clin Psychiatry* 73(7), 931-939 (2012). 74 patients. | Both approaches reduced panic severity, so the benefit probably comes from shared factors (expectation, facing bodily sensations, attention to slow regular breathing) rather than CO2 itself. This is why the app avoids claiming a mechanism. |
| **Stephen Hughes, Haipeng Liu, Dingchang Zheng** | [Influences of Sensor Placement Site and Subject Posture on Measurement of Respiratory Frequency Using Triaxial Accelerometers](https://doi.org/10.3389/fphys.2020.00823). *Frontiers in Physiology* 11, 823 (2020). 34 healthy adults. | Accelerometer error was under 0.03 Hz (about 2 breaths/min) at any site or posture, and smaller when lying down. This is why the app asks you to lie on your back with the phone on your chest or belly. |
| **Landreani and colleagues** (Politecnico di Milano) | [Smartphone triaxial accelerometer for respiratory frequency during controlled breathing](https://re.public.polimi.it/bitstream/11311/1045105/1/137-402_Landreani.pdf) (conference paper). | Used the Lomb-Scargle periodogram for unevenly sampled accelerometer data, which informs the spectral estimator in `src/dsp.js`. |

More detail, and what each result does *not* show, is in [`docs/EVIDENCE.md`](docs/EVIDENCE.md).

### Art and software

- **[ascii.rest](https://ascii.rest)** by [@bas3line](https://github.com/bas3line) ([source](https://github.com/bas3line/ascii), MIT). The animated banner, the campfire, aurora, whale, candle and jellyfish art in this README, and every ASCII scene in the app come from this library.
- **[React](https://react.dev)** and **[Vite](https://vitejs.dev)** (with `@vitejs/plugin-react` and `@vitejs/plugin-basic-ssl`).
- **[Capacitor](https://capacitorjs.com)** by Ionic, with **[`@capacitor-community/text-to-speech`](https://github.com/capacitor-community/text-to-speech)** and **[`@capacitor/assets`](https://github.com/ionic-team/capacitor-assets)**, for the Android build.
