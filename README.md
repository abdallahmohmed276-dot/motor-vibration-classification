# Motor Vibration Fault Classification

A vibration sensor on a motor produces a time series. Different mechanical problems leave different
signatures in that signal, so a model that reads the signal can tell you what is wrong before someone
has to open the machine.

This project classifies four motor conditions from **one second of vibration data sampled at 2000 Hz**
(1800 rpm motor), using two models side by side: a Logistic Regression baseline and a Random Forest.

| Class | What is happening |
|---|---|
| `normal` | healthy motor, only the running frequency and sensor noise |
| `imbalance` | mass off-centre on the rotor, one strong peak at the running speed |
| `misalignment` | shaft and coupling not in line, strong peaks at two and three times the running speed |
| `bearing_fault` | damaged rolling element, short high-frequency impacts repeating at a fixed rate |

![One sample per class](figures/01_one_sample_per_class.png)

## Results

| Model | 5-fold CV accuracy | Held-out test accuracy |
|---|---|---|
| Logistic Regression | 0.907 | 0.867 |
| Random Forest | 0.891 | 0.889 |

The two models are within noise of each other, and the notebook says so instead of picking a winner.
Logistic Regression scores higher in cross-validation and lower on the test set; a gap that changes
direction between two views of the same data is not a real difference. What the forest does show is
better recall on `misalignment` (0.711 against 0.644), the class that only separates when several
features are read together.

Every error in the confusion matrices sits between `imbalance` and `misalignment`, which is the
correct answer for this data: both raise the running-frequency peak, and misalignment only separates
itself through the 2x and 3x harmonics, which measurement noise blurs. `normal` and `bearing_fault`
come out clean.

![Confusion matrices](figures/03_confusion_matrices.png)

## The data

No sensor was available for this project, so the signals are simulated from the physics of each fault
type: harmonic content, impact repetition and structural resonance, with random amplitude variation,
speed jitter and measurement noise on every sample. That gives **600 signals, 150 per class**.

One detail matters more than it looks: the measurement noise is the **same for every class**
(`NOISE = 0.75`). If each class had its own noise level, the model would learn to read the noise floor
instead of the fault, and the standard deviation alone would separate the classes perfectly. Equal
noise forces the model to work from the shape and frequency content of the vibration, which is what a
real condition-monitoring system has to do.

## Features

Each 2000-sample signal is compressed into 16 numbers, so a classifier can work with it.

**Time domain (9):** `rms`, `peak`, `crest_factor` (peak / rms), `kurtosis` (spikiness, the classic
bearing-fault indicator), `skewness`, `std`, `mean_abs`, `shape_factor`, `impulse_factor`.

**Frequency domain (7):** `dominant_freq`, `spectral_centroid`, `spectral_entropy`, and the share of
energy in four bands: 0-100 Hz (running speed), 100-300 Hz (harmonics), 300-600 Hz, and 600-1000 Hz
(resonance, where bearing impacts live).

![Feature distributions](figures/02_feature_distributions.png)

![Feature importance](figures/04_feature_importance.png)

The running-speed band and the spectral centroid carry most of the diagnosis, which is what you would
instrument and monitor on a real machine.

## Project structure

```
motor-vibration-classification/
├── motor_vibration_classification.ipynb   # the full project, already executed with all outputs
├── figures/                               # every figure the notebook produces
│   ├── 01_one_sample_per_class.png
│   ├── 02_feature_distributions.png
│   ├── 03_confusion_matrices.png
│   └── 04_feature_importance.png
├── requirements.txt
└── README.md
```

## How to run it

```bash
pip install -r requirements.txt
jupyter notebook motor_vibration_classification.ipynb
```

Then run all cells. The whole notebook runs in a few seconds: the signals are simulated, so there is
no dataset to download and nothing to configure. Re-running the figures cell writes the four PNGs into
`figures/`.

## Limits of this project

The signals are simulated from fault physics, not recorded from a real motor. Four textbook fault
types are modelled, and real machines fail in more ways, often with several faults present at once. A
real deployment would need measured data across several speeds and loads, and a test protocol that
keeps whole machines or recording sessions out of the training set.
