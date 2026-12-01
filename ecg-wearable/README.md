# Motion-Robust Wearable ECG

A single-lead wearable ECG built from an ESP32 and AD8232 boards, plus a browser monitor and a signal-processing pipeline written from scratch to keep the trace readable while the wearer moves.

![Denoising demo on synthetic data](docs/figures/denoise_demo.png)

*Figure 0: The denoiser on a synthetic recording. Grey is the noisy input, colour is the cleaned output. Real recordings are not in this repo for privacy.*

> **Not a medical device.** This is a learning and portfolio project. It has not been validated against clinical equipment and must not be used to diagnose or monitor any condition.
>
> Want the math? Read [docs/MATH.md](docs/MATH.md). Want the honest results? Read [docs/RESULTS.md](docs/RESULTS.md).

## Table of Contents

- [Description](#description)
- [Features](#features)
- [My Contribution](#my-contribution)
- [Results and Limitations](#results-and-limitations)
- [How to Run It](#how-to-run-it)
- [Repository Layout](#repository-layout)
- [Roadmap](#roadmap)
- [Authorship and AI Assistance](#authorship-and-ai-assistance)
- [Author Info](#author-info)
- [License](#license)

## Description

### Why a clean single lead matters

An electrocardiogram (ECG) records the heart's electrical activity through electrodes on the skin. Doctors spot irregularities, such as arrhythmias, by reading the timing and shape of each beat. That works best if the trace is clean. When the wearer walks, stands up, or tenses their muscles, motion and muscle noise can bury the beats entirely, and a monitor that goes blank during movement might miss crucial data. 

### What this project is

I wanted a holter monitor that keeps a continuous clean single-lead trace even while if the person is active. The approach has two halves:

1. **Hardware redundancy.** Two AD8232 boards with separate electrodes record at the same time, so if one fails, the other may still be good.
2. **Software that adapts to noise.** A browser page filters each board, estimates how noisy it is, smooths the trace more when it is noisy and less during the sharp QRS spike, and switches to the better board automatically.

[Back To The Top](#motion-robust-wearable-ecg)

## Features

- **ESP32 + AD8232 acquisition** at 250 samples per second with 4x oversampling, over USB serial or Bluetooth LE.
- **Two-board mode** with automatic selection of the cleaner board, and handling for leads-off and amplifier saturation.
- **Web monitor** (one HTML file, no install) with live trace, heart rate, recording to CSV, and review mode.
- **Filter chain:** baseline removal, 60 Hz notch, low-pass, all as biquads, plus zero-phase filtering for review.
- **Noise-adaptive Kalman smoother** with an RTS backward pass, whose bandwidth narrows with noise and opens inside the QRS.
- **Beat detection and BPM** in the Pan-Tompkins style.
- **A Python reference implementation** of the denoiser with tests, including a test that checks the browser's JavaScript gives the same answers.
- **MATLAB scripts and data export** for exploring real recordings.

![Signal path from skin to screen](images/fig1_system.png)

*Figure 1 (above) is the full signal path. Each box is explained in [docs/MATH.md](docs/MATH.md).*

[Back To The Top](#motion-robust-wearable-ecg)

## Key Findings

Standing (clean) versus moving (motion artifact), board A

![Findings](images/fig10_Findings.png)

*Figure: the same device and the same detector on a recording made standing still (top) and while moving (bottom). Orange triangles are detected beats. The bar along the bottom is the signal-quality label for the surrounding 5 s.*

- With the electrodes well placed, both boards recorded clear beats in four conditions (lying still, slow breathing, standing). Standing gave 20 beats in 15 s on both boards, at the same rate (75 bpm).
- Motion is the main unsolved problem. During movement and while flexing, noise between beats was about four times higher than at rest, and beats could not be picked out reliably even by eye.
- The device now says when it cannot be trusted: a signal-quality label marks the stretches where the heart rate should not be believed, instead of showing a confident number.
- Powering the board from a battery lowered noise in the 40-55 Hz range by roughly 14 times compared with an earlier laptop-powered recording (one recording each; not yet repeated under identical conditions).
- Aliasing was ruled out as the main noise source: a test at 1000 samples per second found no meaningful energy between 125 and 500 Hz. So there was no need for any anti-aliasing 

## My Contribution

This section is a first-person log of what I did and what I learned. Working on this project alone means that the entire project is based on my contributions 

### 1. Getting a signal at all

The AD8232 outputs an analog voltage centred at half the supply, with a gain of about 1100. The ESP32 reads it with its ADC. The first lesson was wiring a breadboard. Ensuring that everything was connected properly was pivotal since the ECG is based on the change in voltages, so any loose connection would give useless data. Next was how to overcome the constraint of having a breadboard too small for the ESP32 limiting me to only one side. I learned which pins to use: the ESP32's ADC2 pins stop working for analog reads when WiFi or Bluetooth is on, so I moved everything to ADC1 pins (32, 33, 34, 35, 36, 39). Details are in [docs/HARDWARE.md](docs/HARDWARE.md).

### 2. Understanding sampling and aliasing

Sampling at 250 Hz means anything above 125 Hz folds back into the visible range. The ESP32 has no anti-alias filter in front of its ADC, so interference above 125 Hz can appear as a false signal below it. A 300 Hz tone shows up at 50 Hz, as Figure 2 shows. To ensure that no such effect was happening, I upped the sampling to 1000 Hz and read if there were any bands above the 250 hz. Seeing that there was nothing help me confirm that folding was not the cause of more noise. 

![Aliasing](images/fig2_aliasing.png)

*Figure 2: Aliasing. Data simulated to emulate my test at 1 kHz*

### 3. Filtering without moving the beat

A filter that runs once in one direction delays the signal. For review I run each filter forward then backward, which cancels the delay so the R wave stays at the right time (Figure 3). This cannot be done live, because it needs future samples, so live mode uses a short delay instead.

![Zero-phase filtering](images/fig3_zero_phase.png)

*Figure 3: One pass delays the R peak by 12 ms. Forward plus backward does not.*

### 4. A smoother that adapts to noise

The central idea is a Kalman smoother that treats the clean trace as a smooth curve observed through noise. How hard it smooths depends on a noise estimate, and a mask for the QRS tells it to relax there so the spike is not flattened. Figure 4 shows the measured bandwidth for three situations.

![Adaptive bandwidth](images/fig4_bandwidth.png)

*Figure 4: The -3 dB bandwidth is about 13 Hz when quiet, 6 Hz in muscle noise between beats, and 23 Hz inside the QRS.*

### 5. Choosing between two boards

Both boards are always recorded. The page scores each by noise divided by beat size and switches when the other is clearly better for a few seconds. A bad board (leads off or stuck at an amplifier limit) triggers an immediate switch. My first version switched 118 times in one test recording because it reacted to every brief rail hit; adding averaging and a minimum dwell time brought that to 8.

![Switching logic](images/fig5_switching.png)

*Figure 5: The board-selection logic. The thresholds are my own guesses and have not been tuned on enough data.*

### 6. Wiring

![Wiring diagram](images/fig6A_wiring_diagram.png)
*Figure 6A : Wire diagram of two-board prototype.*

![Wiring photo](images/fig6b_wiring_photo.jpg)
*Figure 6b : Photo of the two-board prototype.*

Sharing the right-leg (RL) electrode between boards is fine. Sharing the left-arm (LA) electrode made both boards fail together in my test, with a correlation of 0.96 while standing, so each board should have its own LA.

### 7. The test that did not go well

I recorded a short test: lying still, tapping the electrodes, then standing up around 30 seconds in. Tapping did not trigger a false switch, and the rhythm looked similar to ventricular tachycardia, giving me the confidence in the device still working under arrhythmias. When I stood up, the beats were mostly lost, with gaps of about three seconds. Figure 7 shows why: interference between 40 and 55 Hz rose by orders of magnitude, and Figure 8 shows the amplifier hitting its limits.

![Spectrum](images/fig7_spectrum_standing.png)

*Figure 7: Noise spectrum for board A, lying still versus standing. The big 40-55 Hz hump while standing is unexplained.*

![Bands over time](images/fig8_bands_over_time.png)

*Figure 8: Noise by band over the recording, and the share of samples stuck at an amplifier limit. Software cannot recover beats that are buried this deep; this is a hardware problem.*

What I took from it: the software behaved as designed, but no filter helps when the signal is saturated. The next steps are hardware, listed in the roadmap.

[Back To The Top](#motion-robust-wearable-ecg)

## Results and Limitations

### Results

**Test setup.** Recordings were made with the two-board setup at 250 samples per second. The left-arm (LA) to right-arm (RA) electrode distance was about 7 cm, and the two RA electrodes were 5-7 cm apart. [Who was recorded and where on the body the electrodes were placed.] Each recording is 15-32 s long, so the numbers below describe these recordings and not long-term performance.

![Standing (clean) versus moving (motion artifact), board A](images/fig9_beats_clean_vs_motion.png)

*Figure: the same device and the same beat detector on a recording made standing still (top) and while moving (bottom). Orange triangles are detected beats. The bar along the bottom is the signal-quality label (green good, amber fair, red poor) for the surrounding 5 s.*

| Condition | Length | Heart rate | Beat-to-noise ratio (board A / B) | Boards agree on beats* |
|---|---|---|---|---|
| Still, battery power | 32 s | 65 bpm | 21 / 24 | 0.96 |
| Still, laptop power | 15 s | 63 bpm | 20 / 19 | 0.91 |
| Slow breathing | 25 s | 75 bpm | 11 / 14 | 0.98 |
| Standing | 15 s | 75 bpm | 24 / 20 | 1.00 |
| Flexing muscles | 29 s | not reliable | 5 / 5 | 0.64 |
| Moving | 18 s | not reliable | 6 / 6 | 0.64 |

Beat-to-noise ratio is the median beat height divided by the noise level between beats, measured on the signal band-passed from 5 to 20 Hz, in millivolts at the amplifier output pin.
*Agreement is the F1 score (1.00 is perfect) between the beats found independently on board A and on board B, counting two beats as the same if they fall within 40 ms.

**What the recordings show**

- **Rest, breathing and standing give clear beats on both boards.** Standing gave 20 beats in 15 s on both boards, at the same rate.
- **Flexing and moving are about 3-5 times worse** in beat-to-noise ratio. The trace is dominated by motion artifact, and for flexing also by muscle activity. The beats cannot be picked out reliably, even by eye.
- **Simple filtering helps only a little.** Band-passing the moving recording from 10 to 25 Hz raised the ratio on board A from about 6 to about 10, still well below the resting recordings. Averaging the two boards did not help, because most of the noise during movement is shared between them.
- **The device now flags what it cannot read.** The signal-quality label marked the flexing recording as almost entirely poor and the moving recording as mostly fair or poor, while the resting and standing recordings were mostly good. A heart rate shown for a poor stretch should not be trusted.

**Change since my first standing test.** My first standing test (Nov 17) lost most of the beats. Both boards were at their amplifier limits for much of it, and the spectrum had strong peaks near 22 and 45 Hz. Later standing recordings were clean. Between those tests I changed several things at once: the power source (battery instead of laptop USB power), the electrode placement and spacing, the right-arm connections on board B, and [the third electrode, if you changed it]. I cannot say which change mattered most. On battery power the 40-55 Hz band was about 14 times smaller than in the Nov 17 recording, and the 60 Hz mains band about half as large. These came from different sessions, so I treat the 14x as a lead to be repeated under identical conditions, not as a result.

**Aliasing check.** At 250 samples per second, anything above 125 Hz can fold into the band being measured. To test for this I sampled at 1000 samples per second and looked at the spectrum up to 500 Hz. [Your result in your own words: nothing meaningful between 125 and 500 Hz, and the spike near 50 Hz stayed at the same frequency.] So aliasing from that range is not the main noise source here. The test does not rule out noise faster than 500 Hz.

**Board switching.** Adding averaging and a minimum dwell time cut the number of board switches from 118 to 8 in one test [which recording]. The switching thresholds are untuned guesses.

### Limitations

- **Not validated against a reference.** There is no comparison with a commercial ECG and no hand-labelled beats. Beat detection was checked by seeing whether the two boards, which have independent noise at rest, find the same beats. That is a consistency check, not proof of accuracy.
- **Very small sample.** [Number of people] were recorded, each for under a minute per condition. Nothing here shows how it performs on other people, other skin types, or over hours.
- **Motion is not solved.** The moving and flexing recordings remain unreadable. I have not separated the cause into cable motion, skin-electrode motion and muscle activity, so I cannot say how much of it a patch design with no long leads would remove.
- **The shared left-arm electrode.** In my Nov 17 standing test both boards failed together, with a correlation of 0.96. That is consistent with a shared LA electrode being a single point of failure, but two boards stuck at their amplifier limits would also correlate, so it does not prove the cause. In later recordings the boards' noise was mostly independent at rest (correlation about -0.35 to -0.08) and rose to about 0.55 during movement. Giving each board its own LA electrode is a planned test.
- **Noise sources are not identified.** The peaks near 22 and 45 Hz (laptop power) and near 33 and 66 Hz (battery power) have unknown origins. Power-supply switching noise and aliasing of faster interference are hypotheses I have not yet tested.
- **Hobby-grade hardware.** The ESP32's built-in 12-bit converter is noisy and nonlinear. A dedicated digital ECG front end would take it out of the signal path.
- **Board B has not been stable in every session.** One recording had it stuck at its amplifier limit because of a poor right-arm connection. [Current status.]
- **Thresholds were tuned on a few recordings.** The signal-quality cut-offs come from six recordings of one person and need re-checking on new data. The web monitor still uses an earlier, simpler beat detector. The improved detector with the quality label is implemented and tested in Python (`analysis/beats.py`).
- **Bluetooth** is implemented but [not yet validated on hardware].
- **Not a medical device.** This is a learning and research prototype with no clinical validation. It must not be used to make health decisions.

More detail is in [docs/RESULTS.md](docs/RESULTS.md).

[Back To The Top](#motion-robust-wearable-ecg)

## How to Run It

**Web monitor.** Open `web/ecg_monitor.html` in Chrome or Edge. Connect over USB serial, or over Bluetooth to the device named `ECG-ESP32`. With no hardware, load `data/synthetic_two_board.csv`.

**Python reference and tests.**

```bash
pip install -r requirements.txt
cd analysis
python demo_denoise.py          # makes the denoise figure
python -m pytest tests          # 10 tests
python make_figures.py          # regenerates images/
```

**Firmware.** Open one of the sketches in `firmware/` in the Arduino IDE. Pin tables are in [docs/HARDWARE.md](docs/HARDWARE.md).

**MATLAB.** See `analysis/matlab/` and [docs/LEARNING_PATH.md](docs/LEARNING_PATH.md).

[Back To The Top](#motion-robust-wearable-ecg)

## Repository Layout

| Path | What it holds |
|---|---|
| `web/` | The browser monitor |
| `firmware/` | ESP32 sketches (USB, BLE, two-board) |
| `analysis/` | Python reference denoiser, tests, figure scripts |
| `analysis/matlab/` | MATLAB versions of the filters and Kalman smoother |
| `docs/` | Math, results, hardware notes, learning path |
| `images/` | Figures used in this README |
| `data/` | Synthetic data only |

[Back To The Top](#motion-robust-wearable-ecg)

## Roadmap

- Add a marker button and an accelerometer for motion reference.
- Flag rhythm irregularities and benchmark on the MIT-BIH database.
- Gate BPM on signal quality.
- Design PCB board to eliminate need for wires
- Create a CAD model of the housing

[Back To The Top](#motion-robust-wearable-ecg)

## Authorship and AI Assistance

<!-- EDIT THIS so it is exactly true. -->
I designed the experiments, built and wired the hardware, and collected all recordings. The firmware, web page, analysis code and documentation were written with help from an AI assistant (Anthropic's Claude), working from my requirements and data. The filters are industry standards and I based my own filters off others 

[Back To The Top](#motion-robust-wearable-ecg)

## Author Info

- Name: `Aiden Sorrels`
- LinkedIn: `<your link>`
- GitHub: `https://github.com/Aide0008`

[Back To The Top](#motion-robust-wearable-ecg)

## License

MIT. See [LICENSE](LICENSE).
