# CWRU Bearing Fault Benchmark: Reproduction and Noise Extension

**Author:** Moosa Jilani, MS Robotics and Artificial Intelligence, SMME, NUST
**Course:** Advanced Python Programming, capstone project (Track A: research)

This project reproduces the main result of:

> J. Hendriks, P. Dumond and D. A. Knox, "Towards better benchmarking using the CWRU bearing fault dataset," *Mechanical Systems and Signal Processing*, vol. 169, 108732, 2022.

It then extends that result by testing how the WDCNN model copes with noisy signals.

## The problem

Many bearing-fault CNNs score above 90% on the CWRU dataset, but the usual test splits the data by **motor load**, so the **same physical bearings** end up in both the training and the test set. The network can score well by recognising the bearing rather than the fault.

Hendriks et al. proposed splitting the data by **fault size** instead, so the test bearings are always new. Accuracy then drops sharply.

**Extension question:** when the test bearings are new, how much does WDCNN's accuracy fall when Gaussian noise (SNR from 10 to 0 dB) is added to the test signals?

## Notebooks

Run them in order in Google Colab:

| Notebook | What it does |
|---|---|
| `01_build_datasets.ipynb` | Downloads the 57 CWRU files (12 kHz drive-end), cuts them into 2048-point windows (97% overlap) and builds datasets A–F |
| `02_reproduce_wdcnn.ipynb` | Builds WDCNN in PyTorch, trains and tests all 12 cases with 3 seeds each, compares the results with the paper and saves the trained models |
| `03_noise_extension.ipynb` | Reloads the saved models and tests them on noisy signals (clean, 10, 8, 6, 4, 2, 0 dB) |

## How to run

1. Open each notebook in Colab. There is an "Open in Colab" link at the top of each notebook.
2. Turn on the GPU: **Runtime → Change runtime type → T4 GPU**.
3. Mount Google Drive when asked. The notebooks save their data, models and results in a Drive folder. Set the `WORK_DIR` line near the top of each notebook to the same folder.
4. Run notebook 01, then 02, then 03.

The raw `.mat` files and the built datasets are **not** stored in this repo because they are large. Notebook 01 downloads and rebuilds them.

## Datasets

| Framework | Set | Load (hp) | Fault sizes (inch) |
|---|---|---|---|
| Original (split by load) | A / B / C | 1 / 2 / 3 | 0.007, 0.014, 0.021 |
| Proposed (split by fault size) | D / E / F | 1, 2, 3 | 0.007 / 0.014 / 0.021 |

There are 7 classes: healthy, plus inner-race, ball and outer-race faults on the drive-end or fan-end bearing.

## Key results

**Reproduction** (average test accuracy over 6 cases, 3 seeds each):

| Framework | Hendriks et al. | This work |
|---|---|---|
| Original (same bearings) | 90.6% | **90.7%** |
| Proposed (new bearings) | 36.2% | **34.8%** |

**Noise extension** (average test accuracy, training data always clean):

| Test SNR | Clean | 10 dB | 8 dB | 6 dB | 4 dB | 2 dB | 0 dB | Drop |
|---|---|---|---|---|---|---|---|---|
| Original | 90.7 | 86.4 | 81.7 | 73.4 | 63.7 | 54.5 | 44.8 | **−45.9** |
| Proposed | 34.8 | 35.3 | 35.8 | 36.5 | 36.7 | 35.2 | 32.7 | **−2.1** |

**Finding:** noise hurts badly on bearings the network has already seen, but barely changes anything on new bearings, because there the network is already close to failing. WDCNN's noise robustness cannot be judged on reused bearings.

Full details are in the paper: [`CWRU_Paper.pdf`](CWRU_Paper.pdf).

## Settings

- **Network:** WDCNN (Zhang et al., 2017), time input, 54,207 weights
- **Training:** Adam, learning rate 0.0005, 4 epochs, batch size 64 (my choice; not given in the paper), seeds 0, 1 and 2
- **Noise:** white Gaussian, set per window from the window's own power, fixed seed 123, test data only

## Tools

Python, PyTorch, NumPy, SciPy, pandas and Matplotlib, run on Google Colab.


## Use of AI tools

Claude (Anthropic) was used to help write the code and draft the paper. All results come from my own runs of the notebooks.
