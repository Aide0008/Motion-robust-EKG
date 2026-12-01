> The summary of results is in the [main README](../README.md). This file has the detailed analysis.

---

## Later recordings (Nov 25-26)

Six recordings with the two-board setup at 250 samples per second. The left-arm (LA) to right-arm (RA) distance was about 7 cm, and the two RA electrodes were 5-7 cm apart. [Who was recorded, and where the electrodes went.]

| Condition | Length | Heart rate | Beat-to-noise (A / B) | Boards agree on beats |
|---|---|---|---|---|
| Still, battery power | 32 s | 65 bpm | 21 / 24 | 0.96 |
| Still, laptop power | 15 s | 63 bpm | 20 / 19 | 0.91 |
| Slow breathing | 25 s | 75 bpm | 11 / 14 | 0.98 |
| Standing | 15 s | 75 bpm | 24 / 20 | 1.00 |
| Flexing muscles | 29 s | not reliable | 5 / 5 | 0.64 |
| Moving | 18 s | not reliable | 6 / 6 | 0.64 |

**Definitions.** *Beat-to-noise* is the median beat height divided by the noise level between beats, measured on the signal band-passed from 5 to 20 Hz, in millivolts at the amplifier output pin. *Boards agree* is the F1 score (1.00 is perfect) between the beats found independently on board A and board B, counting two beats as the same if they are within 40 ms. This is a consistency check, not an accuracy measure: there is no reference ECG or hand-labelled beats.

**What the table shows.** Rest, breathing and standing give clear beats on both boards. Standing gave 20 beats in 15 s on both boards at the same rate. Flexing and moving are 3-5 times worse and cannot be read reliably, even by eye.

**What I tried on the moving recording.**
- Band-passing from 10 to 25 Hz raised board A's beat-to-noise from about 6 to about 10, and made its detected beat spacing regular, but it is still well below the resting recordings.
- Averaging the two boards did not help (6.2 to 6.8 at best), because the noise during movement is largely shared between them.
- A polarity check (dropping beats that point against the usual direction in noisy stretches) gave plausible heart rates but lowered the board agreement, so I do not use it.
- The signal-quality label marked the flexing recording as almost entirely poor and the moving recording as mostly fair or poor, while resting and standing recordings were mostly good.

## What changed between the Nov 17 and later standing tests

The Nov 17 standing test lost most of the beats, with both boards at their amplifier limits for much of it. Later standing recordings were clean. Several things changed together: the power source (battery or a laptop on battery instead of laptop USB power), electrode placement and spacing, the right-arm connections on board B, and [the third electrode, if you changed it]. I cannot say which change mattered most.

## Noise investigation

**Aliasing at 250 Hz.** With a 250 Hz sampling rate, anything above 125 Hz folds into the measured band. I sampled at 1000 Hz and looked at the spectrum up to 500 Hz with the Dev tab. [Your result in your own words: nothing meaningful between 125 and 500 Hz, and the spike near 50 Hz stayed at the same frequency.] That makes aliasing from that range an unlikely main cause. It does not rule out interference faster than 500 Hz, and it was tested on [laptop power / which power source].

**Power source.** Strongest peaks above 10 Hz (whole recordings):

| Recording | Power | Peaks |
|---|---|---|
| Nov 17, standing | laptop USB | about 22.5, 44.9 and 60 Hz |
| Nov 25, standing | battery | about 33.2, 59.6 and 60.5 Hz |
| Nov 26, still | laptop on its charger | 22.5 and 60 Hz |
| Nov 26, still and others | battery | 33.2 Hz, with a smaller one at 66.4 Hz |

On board A the 40-55 Hz band measured about 485 mV rms in the Nov 17 recording and about 34 mV rms in the Nov 25 battery recording (about 14 times lower), and the 60 Hz mains band about 179 mV against about 83 mV. These came from different sessions, so I treat the 14x as a lead to be repeated under identical conditions. The origin of the peaks is not known. Switching noise from each power supply is a hypothesis, and so is aliasing of faster interference, which I plan to test by changing the sampling interval slightly: a real signal stays at the same frequency and an aliased one moves.

## Board correlation

On Nov 17, both boards failed together while standing, with a correlation of 0.96, which is consistent with the shared LA electrode being a single point of failure. It does not prove it, because two boards stuck at their amplifier limits would correlate anyway. In the later recordings the boards' noise was mostly independent at rest (correlation about -0.35 to -0.08, with each board having its own RA electrode) and rose to about 0.55 during flexing and movement. A test with a separate LA electrode per board is planned to see whether that decouples them.
