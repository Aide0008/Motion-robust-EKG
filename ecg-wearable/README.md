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
  
| Part | Status |
|---|---|
| USB streaming, two boards, 250 Hz | Working |
| Bluetooth streaming | Working |
| Filtering and Kalman smoother | Tested on synthetic data and recordings |
| Automatic board switching | Implemented; thresholds untuned |
| Beat detection and quality label | Tested in Python, not yet in the web page |
| Dev (spectrum) tab | Working |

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

### Where the noise comes from
- **Aliasing:** I sampled at 1000 Hz to check whether noise above 125 Hz was folding into the band. Nothing meaningful showed between 125 and 500 Hz.
- **Power source:** on battery, the 40-55 Hz band was about 14× smaller than on laptop power, and a different peak appeared near 33 Hz. The source is unknown, so I treat this as a lead, not a result.
- **Dev tab:** the web monitor's Dev tab shows the frequency spectrum of the raw signal for each board, which is how I found the above.

Details and caveats are in [docs/RESULTS.md](docs/RESULTS.md).

![Spectrum](images/fig7_spectrum_standing.png)

*Figure 7: Noise spectrum for board A, lying still versus standing. The big 40-55 Hz hump while standing is unexplained.*

![Bands over time](images/fig8_bands_over_time.png)

*Figure 8: Noise by band over the recording, and the share of samples stuck at an amplifier limit. Software cannot recover beats that are buried this deep; this is a hardware problem.*

What I took from it: the software behaved as designed, but no filter helps when the signal is saturated. The next steps are hardware, listed in the roadmap.

[Back To The Top](#motion-robust-wearable-ecg)

## Results and Limitations

![Standing (clean) versus moving (motion artifact), board A](images/fig9_beats_clean_vs_motion.png)

*Same device and detector, standing still (top) and moving (bottom). Orange triangles are detected beats; the bar below each trace is the signal-quality label (green good, amber fair, red poor).*

Two-board recordings at 250 Hz, 15-32 s each.

| Condition | Heart rate | Beat-to-noise (A / B) | Boards agree* |
|---|---|---|---|
| Still (battery power) | 65 bpm | 21 / 24 | 0.96 |
| Still (laptop power) | 63 bpm | 20 / 19 | 0.91 |
| Slow breathing | 75 bpm | 11 / 14 | 0.98 |
| Standing | 75 bpm | 24 / 20 | 1.00 |
| Flexing | not reliable | 5 / 5 | 0.64 |
| Moving | not reliable | 6 / 6 | 0.64 |

Beat-to-noise = median beat height ÷ noise between beats (5-20 Hz, mV at the amplifier pin). *Agreement = F1 score between beats found separately on each board (1.00 is perfect).

**Findings**
- Rest, breathing and standing give clear beats on both boards. Flexing and moving are 3-5 times worse and unreadable; the quality label flags them instead of showing a confident heart rate.
- My first standing test (Nov 17) lost the beats. Later standing recordings were clean, but I changed several things at once (power source, electrode placement, wiring), so I can't say which mattered. On battery power the 40-55 Hz noise band was about 14× smaller, from a different session, so I treat that as a lead.
- A 1 kHz test found no meaningful peaks above 125 hz, so aliasing is not the main noise source. Details in [docs/RESULTS.md](docs/RESULTS.md).

**Limitations**
- Not validated against a reference ECG or hand-labelled beats; beat detection was checked only by whether the two boards agree.
- 2 people were recorded, under a minute per condition.
- Motion artifact is unsolved, and I haven't separated cable motion from skin and muscle motion.
- The two boards share one left-arm electrode; separate ones are a planned test.
- Quality thresholds and board-switching thresholds are untuned guesses; Bluetooth is [not yet validated on hardware].
- Not a medical device. No clinical validation.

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

- Compare against a reference ECG and benchmark beat detection and quality labels on the MIT-BIH database.
- Test a separate left-arm electrode per board, in motion, to see whether the boards' noise becomes independent.
- Measure signal size against electrode spacing (7, 5 and 3.5 cm) to choose the patch dimensions.
- Add an accelerometer for motion-artifact rejection.
- Design a flexible-PCB patch that removes the long leads, then a version with the amplifier on the patch.
- Port the improved beat detector and quality label into the web monitor.

[Back To The Top](#motion-robust-wearable-ecg)

## Authorship and AI Assistance

I designed the experiments, built and wired the hardware, and collected all recordings. The firmware, web page, analysis code and documentation were written with help from an AI assistant (Anthropic's Claude), working from my requirements and data. The filters are industry standards and I based my own filters off others 

[Back To The Top](#motion-robust-wearable-ecg)

## Author Info

- Name: `Aiden Sorrels`
- GitHub: `https://github.com/Aide0008`

[Back To The Top](#motion-robust-wearable-ecg)

## License

MIT. See [LICENSE](LICENSE).
