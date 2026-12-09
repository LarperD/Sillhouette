<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/banner.dark.svg">
  <img alt="Sillhouette: breathe slower. rest." src="docs/art/banner.svg">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/campfire.dark.svg">
  <img alt="a campfire, in ascii" src="docs/art/campfire.svg" width="32%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/aurora.dark.svg">
  <img alt="an aurora, in ascii" src="docs/art/aurora.svg" width="32%">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/whale.dark.svg">
  <img alt="a whale, in ascii" src="docs/art/whale.svg" width="32%">
</picture>

<br>

A calm, offline breathing guide. Rest your phone on your chest, and Sillhouette measures your breathing from the motion sensor, then leads you toward a slower rhythm with sound and a spoken guide.

<sub>Thai interface · React + Vite · Android via Capacitor · art by <a href="https://ascii.rest">ascii.rest</a></sub>

</div>

<br>

> **Not a medical device.** Sillhouette is a relaxation aid only. It does not diagnose or treat panic disorder or any other condition. If you feel dizzy, light-headed, or short of breath, stop and breathe normally. If you have chest pain or serious difficulty breathing, seek medical help (in Thailand: 1669).

## Contents

[Features](#features) · [How measurement works](#how-the-measurement-works) · [Getting started](#getting-started) · [Android](#build-an-android-app-capacitor) · [Structure](#project-structure) · [Research](#research-behind-the-design) · [Credits](#credits)

## Features

- **Breathing-rate measurement** using the phone's accelerometer (`devicemotion`). Chest rise and fall tilts the phone slightly, and the app turns that into breaths per minute.
- **Guided breathing** at about 6 breaths per minute (in 4 s, out 6 s).
- **Breath-linked tone**: a 852 Hz tone whose loudness follows your breathing rate (faster breathing is louder, slower is quieter).
- **Ambient sound bed**: a campfire plus one randomly chosen nature loop per session, with synthesized rain, wind or stream as a fallback.
- **ASCII scenes** from [ascii.rest](https://ascii.rest) (campfire, snowfall, aquarium, jellyfish, fireflies, rain, candle, whale, aurora) shown while you breathe.
- **Spoken instructions** in Thai using local text-to-speech (no server, no account).
- **One master volume** that scales every sound, plus a spoken-guide on/off toggle. Settings are saved on the device.
- **Session review** with a graph of your rate, unreadable stretches marked, reference lines at 6 and 20 breaths/min, and a comparison of the start and end of the session.
- Fully **offline**. Nothing is uploaded or collected.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/candle.dark.svg">
  <img alt="a candle, in ascii" src="docs/art/candle.svg" width="140">
</picture>

</div>

## How the measurement works

All signal processing is in [`src/dsp.js`](src/dsp.js) as pure functions (no React or DOM), so it can be tested in Node.

1. Raw `devicemotion` samples (~60 Hz, irregular) are block-averaged into uniform bins.
2. A zero-phase Butterworth band-pass keeps only breathing-range frequencies.
3. The signal is split along and across gravity. Tilt axes carry breathing, and the gravity axis carries heartbeat and vibration.
4. The best axis is chosen (PCA plus each tilt axis).
5. The rate is estimated two ways, by spectral peak and by cycle counting, and **only shown when the two agree**.
6. Motion, weak signal and data gaps are detected, and the app says "signal not clear yet" instead of guessing.

Design notes and limitations are in [`docs/EVIDENCE.md`](docs/EVIDENCE.md) (Thai).

### Known limitations

- It needs roughly 20 seconds of data before showing a rate, so values lag behind changes.
- Lying on your back gives the best accuracy. Very shallow or irregular breathing may not be readable.
- `npm run sim` uses synthetic signals and confirms the algorithm against known rates. It has **not** been validated against a clinical reference device. Compare against a one-minute self-count.
- There is no strong scientific evidence that 852 Hz itself relaxes you. Any benefit here comes from the breathing-linked biofeedback, not the frequency.

## Getting started

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev        # dev server on https://<your-ip>:8000
```

Phone motion sensors only work on HTTPS, so the dev server uses a self-signed certificate (`@vitejs/plugin-basic-ssl`) and is exposed on your Wi-Fi (`host: true`). Open the printed network URL on your phone and accept the certificate warning.

| Command | What it does |
|---|---|
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run sim` | Run the breathing-rate estimator against synthetic signals |
| `node scripts/gen-art.mjs` | Regenerate the README art in `docs/art/` |

### Adding your own sounds

- Put nature loops (`mp3`, `ogg`, `wav`, `m4a`, `aac`, `flac`, `webm`) in `src/sounds/nature/`. One is picked at random each session and looped. Short seamless loops of 30 to 120 s work best.
- Put a file named `campfire.mp3` (or another format) in `src/sounds/` to replace the synthesized campfire.
- Restart `npm run dev` after adding files. Vite scans the folder at start-up.
- Record the source and license of every file in [Sound credits](#sound-credits).

Every file is loudness-normalised, so quiet recordings stay audible and loud ones don't clip.

### Changing the ASCII scenes

The app picks from the `PIECES` list at the top of `src/App.jsx`. Run `npx ascii.rest list` to see every available piece name. To use one in your own React code:

```jsx
import { Ascii } from "ascii.rest/react";
<Ascii piece="campfire" />
```

## Build an Android app (Capacitor)

### One-time setup (Arch Linux)

```bash
sudo pacman -S nodejs npm jdk21-openjdk android-tools
yay -S android-sdk-cmdline-tools-latest android-sdk-build-tools android-platform
sudo chown -R $USER /opt/android-sdk
```

Add to `~/.bashrc` or `~/.zshrc`:

```bash
export ANDROID_HOME=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools
```

Accept licenses and install the packages Gradle asks for:

```bash
yes | sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;36.0.0"
```

### Add the Android project

```bash
npm i @capacitor/core @capacitor/android @capacitor-community/text-to-speech
npm i -D @capacitor/cli @capacitor/assets
npx cap init Sillhouette com.yourname.sillhouette --web-dir dist
npm run build
npx cap add android
```

Add this inside `<manifest>` in `android/app/src/main/AndroidManifest.xml` so Android 11+ lets the app find the text-to-speech engine:

```xml
<queries>
  <intent>
    <action android:name="android.intent.action.TTS_SERVICE" />
  </intent>
</queries>
```

### Build and install

```bash
npm run build && npx cap sync android
cd android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Run every `npm` and `npx` command from the **project root**, not from inside `android/`.

### Icon

Put a square 1024x1024 PNG at `assets/icon-only.png`, then:

```bash
npx capacitor-assets generate --android --iconBackgroundColor '#000000'
```

If the old icon still shows, uninstall the app (`adb uninstall <package id>`) and reinstall, because launchers cache icons.

### Fullscreen

Android has no single config flag for hiding both system bars, so `MainActivity.java` hides them using `WindowInsetsControllerCompat`. Add `viewport-fit=cover` to the viewport meta tag in `index.html`, and use `env(safe-area-inset-top)` in your CSS if the phone has a camera cutout.

### Release builds

```bash
cd android
./gradlew assembleRelease     # APK  -> app/build/outputs/apk/release/app-release.apk
./gradlew bundleRelease       # AAB  -> app/build/outputs/bundle/release/app-release.aab (Google Play)
```

Both need a signing key. Create one with `keytool`, put its details in `android/keystore.properties`, and reference it from `signingConfigs` in `android/app/build.gradle`.

- **Never commit** your `.jks` file or `keystore.properties`.
- Back the key up. Without it you cannot ship updates.
- Raise `versionCode` for every release.

For Google Play you also need a privacy policy URL (the app reads motion sensors, though all processing is local), a health-app declaration, and the Data safety form.

### Spoken guide on Android

WebView often has no `speechSynthesis`, so on Android the app uses the native engine through `@capacitor-community/text-to-speech`. In a browser it falls back to `speechSynthesis`.

If you hear nothing, the phone probably lacks a Thai voice. Set **Speech Services by Google** as the preferred engine (Settings, Text-to-speech output) and download the Thai voice data.

## Project structure

```
index.html
vite.config.mjs
scripts/
  sim.mjs              Synthetic-signal test of the estimator
  gen-art.mjs          Regenerates docs/art/*.svg with ascii.rest
docs/
  EVIDENCE.md          Research notes, design rationale, limitations (Thai)
  art/                 README banner and ASCII scenes (animated SVG)
assets/                Icon source for @capacitor/assets
android/               Capacitor Android project
src/
  main.jsx             Entry point
  App.jsx              Main UI and session flow
  LoadingScreen.jsx    ASCII donut and load progress
  Review.jsx           Post-session graph and summary
  VolumePanel.jsx      Master volume and spoken-guide toggle
  Fit.jsx              Layout fitting
  dsp.js               Breathing-rate signal processing
  useBreathing.js      Accelerometer capture and live estimation
  useTone.js           Breath-linked 852 Hz tone
  ambient.js           Campfire and nature sound bed
  useMixer.js          Master volume and saved settings
  useSpeech.js         Speech (native on Android, web fallback)
  useWebSpeech.js      Browser speechSynthesis implementation
  speechText.js        Text cleanup for TTS
  styles.css
  sounds/              Campfire and nature loops
```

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

## Credits

### Art and software

- **[ascii.rest](https://ascii.rest)** by [@bas3line](https://github.com/bas3line) ([source](https://github.com/bas3line/ascii), MIT). The animated banner, the campfire, aurora, whale, candle and jellyfish art in this README, and every ASCII scene in the app come from this library.
- **[React](https://react.dev)** and **[Vite](https://vitejs.dev)** (with `@vitejs/plugin-react` and `@vitejs/plugin-basic-ssl`).
- **[Capacitor](https://capacitorjs.com)** by Ionic, with **[`@capacitor-community/text-to-speech`](https://github.com/capacitor-community/text-to-speech)** and **[`@capacitor/assets`](https://github.com/ionic-team/capacitor-assets)**, for the Android build.
- Thai spoken instructions use the voice installed on your device (browser `speechSynthesis`, or Android's text-to-speech engine).

### Sound credits

Add the source, author and license for every audio file bundled in `src/sounds/`.

| File | Author / source | License |
|---|---|---|
| `src/sounds/campfire.mp3` | _add here_ | _add here_ |
| `src/sounds/nature/river.mp3` | _add here_ | _add here_ |
| `src/sounds/nature/bleach.mp3` | _add here_ | _add here_ |

### Contributors

Add yourself and anyone who helped, for example `- Your Name ([@handle](https://github.com/handle))`.

## License

Add a license of your choice before publishing (for example MIT). `ascii.rest` is MIT-licensed and must keep its license notice if you redistribute it.
