# Classical light for Emulation of Quantum State Tomography and Bell Test

Data-analysis code for the paper *Classical Emulation of Quantum State Tomography
and Bell Test* (Tel Aviv University, advanced physics laboratory).

## Overview

This repository contains a single Jupyter notebook, `QST_processing.ipynb`, that
turns the raw detector videos from the experiment into the figures and numbers
reported in the paper. It does two things:

1. **Bell test (CHSH).** Reads the two-camera videos recorded for each
   analyzer-angle pair, extracts per-pulse intensities, applies an intensity
   threshold to convert intensities into discrete detection events, counts
   coincidences `N(α, β)`, and computes the CHSH Bell parameter `S` together with
   its statistical uncertainty `ΔS`.
2. **Quantum state tomography (QST).** Reads the four-camera videos recorded for
   the 10-, 25-, and 50-bit sequences, builds the detection probabilities in the
   H/V basis, reconstructs the two-qubit density matrices for the correlated
   (|Φ⁺⟩) and anti-correlated (|Ψ⁺⟩) configurations, and computes the state
   fidelity against the ideal Bell states.

It also produces matching **numerical simulations** (binomial model) for both the
fidelity-vs-N convergence and the S-vs-N convergence, used as theoretical
baselines in the paper.

## Repository contents

| File | Description |
|------|-------------|
| `QST_processing.ipynb` | The complete analysis notebook (all steps below). |

The raw detector videos are **not** included in this repository (they are too
large to host here). The notebook expects them in local `recordings/` and
`recordings2/` folders with the layout described under
[Expected data layout](#expected-data-layout); the data are available on request.

## Requirements

Python 3 with:

```
numpy
scipy
matplotlib
opencv-python      # imported as cv2
ipywidgets         # for the interactive crop/time-crop tools
```

Install with:

```bash
pip install numpy scipy matplotlib opencv-python ipywidgets
```

Run inside Jupyter (`jupyter notebook` or `jupyter lab`) — the cropping tools use
interactive widgets and `%matplotlib inline`, so they will not work in a plain
script.

## Expected data layout

The notebook reads videos straight from disk. Each measurement is one folder of
`.mp4` files, with one file per camera (`camera_0.mp4`, `camera_1.mp4`, ...).

**Bell test — `recordings/`:** one subfolder per analyzer-angle pair, named
`"<alpha> <beta>"` (space-separated, degrees), each containing two camera files:

```
recordings/
├── -45 -22.5/
│   ├── camera_0.mp4      # Bob
│   └── camera_1.mp4      # Alice
├── -45 22.5/
├── 0 22.5/
└── ...                   # all 16 (α, β) pairs
```

Camera index → name mapping is `names = ['B', 'A']` (camera 0 = Bob, camera 1 = Alice).

**Tomography — `recordings2/`:** one subfolder per sequence length, each
containing four camera files:

```
recordings2/
├── 10/
│   ├── camera_0.mp4      # Bob  H
│   ├── camera_1.mp4      # Alice H
│   ├── camera_2.mp4      # Alice V
│   └── camera_3.mp4      # Bob  V
├── 25/
└── 50/
```

Camera index → (station, polarization) mapping is
`order = [('B','H'), ('A','H'), ('A','V'), ('B','V')]`.

## How the code works

### The `LabVideo` class (cell 1)

Wraps one camera video. Key methods:

- `__init__(recordings_dir, folder, camera_idx)` — loads all frames of
  `recordings_dir/folder/camera_<idx>.mp4` into memory.
- `make_crop(x1, y1, x2, y2)` — selects the spatial region of interest (the laser
  spot) and sums pixel intensity over it for every frame.
- `make_time_crop(t1, t2)` — trims the recording to the time window that contains
  the actual pulse train.
- `show_crop_selection()` — interactive widget to pick the spatial crop by eye.
- `show_time_crop_selection(*others, labels=...)` — interactive widget to pick the
  time window for several simultaneously recorded cameras at once.
- `post_process_intencities(**find_peaks_kwargs)` — finds the pulse peaks
  (`scipy.signal.find_peaks`), splits the recording into one window per pulse, and
  returns the per-pulse integrated intensity as `pulse_intencities`.

### Part 1 — Bell test (cells 2–12)

1. **Set the data directory** (cell 2): `rec_dir = './recordings'`.
2. **Calibrate the spatial crops** (cell 3) on one example folder using
   `show_crop_selection()`, then reuse those crops for every pair.
3. **Load all angle pairs** (cell 4) into `videos[(α, β)]['A'|'B']`.
4. **Calibrate the time crops** (cell 5) interactively; the chosen windows are
   stored in `time_crops`.
5. **Extract per-pulse intensities** (cell 6) via `post_process_intencities`
   (`prominence=5000, height=5e4`).
6. **Set the detection thresholds** (cell 8):
   `thresh = {'B': 315300, 'A': 719300}` — tune these to your data.
7. **Count coincidences** (cell 10): a pulse is a "hit" if its intensity exceeds
   the threshold; `N[(α,β)]` is the number of pulses where Alice **and** Bob both
   hit.
8. **Compute S** (cell 11) and **S with error** (cell 12). `E(a,b,N)` is the CHSH
   correlation function; `S(...)` / `S_e(...)` combine four angle pairs. The paper
   uses `S_e_max(N) = S_e(0, 45, 22.5, 67.5, N, tot=20)`, where `tot=20` is the
   number of pulses per pair. **Output: the reported Bell parameter `S = 2.59 ± 0.13`.**

> Note: the perpendicular angle in `E` is chosen as `±90°` so the partner pair
> stays inside the measured set (`a-90` if `a ≥ 45`, else `a+90`). Physically
> `α±90°` are the same basis.

### Part 2 — Quantum state tomography (cells 13–23)

1. **Set the data directory** (cell 13): `rec_dir2 = './recordings2'`.
2. **Load the 10/25/50-bit sequences** (cell 14) into
   `videos2[N]['A'|'B']['H'|'V']`.
3. **Crop** spatially (cell 15) and in time (cell 16) for all four cameras of each
   sequence.
4. **Extract per-pulse intensities** (cell 17) (`prominence=40000, height=1e5`).
5. **Set the four per-camera thresholds** (cell 18):
   `thresh2 = {'A': {'H': 1e6, 'V': 4e5}, 'B': {'H': 1e6, 'V': 3e5}}`.
6. **Build detection probabilities** (cell 19): `probs1` is the correlated (|Φ⁺⟩)
   configuration; `probs2` is the anti-correlated (|Ψ⁺⟩) configuration, obtained by
   relabeling Bob's H↔V (equivalent to inserting his 90° half-wave plate).
7. **Reconstruct density matrices** (cells 20–21): `calculate_matrix(probs)` builds
   the 4×4 matrix; off-diagonal coherences are inferred as `√(P_HH·P_VV)` and
   `√(P_HV·P_VH)` (valid because the relative phase is locked at φ = 0).
8. **Compute fidelity** (cells 22–23): `fidelity(r, s)` is the Uhlmann fidelity;
   `p1`, `p2` are the ideal |Φ⁺⟩ and |Ψ⁺⟩ targets.
   **Output: the experimental fidelities in Table I.**

### Simulations (cells 24–26)

- **Fidelity vs N** (cell 24): averages the binomial model over 100 realizations
  per N; produces the simulated curves in the fidelity figure.
- **S vs N** (cell 25): draws coincidence counts from `Bin(tot, ½cos²(α−β))` and
  plots `S` vs pulse count against the CHSH/Tsirelson bound `2√2`.
- **Single-draw simulated fidelities** (cell 26): one representative realization
  per N — these are the `F_sim` values quoted in Table I.

### Publication figures (cells 27–33)

Define a custom "parula" colormap and the state labels, then render the
3D density-matrix bar charts and the thresholded intensity-log grids
(`figsize=(17,20), dpi=300`) used as the paper's figures.

## Reproducing the paper's figures and numbers

Run the notebook top to bottom. The interactive crop cells (3, 5, 15, 16) require
you to select the region/time window and click **Crop**; the spatial/time crops
and the thresholds (cells 8, 18) are the only values you may need to re-tune for a
fresh set of recordings. Once those are set:

- `S(0, 45, 22.5, 67.5, N)` / `S_e_max(N)` → Bell parameter and error.
- the `fidelities` lists and the Table-I cell → tomography fidelities.
- cells 24–25 → simulation figures.
- cells 31–32 → the thresholded intensity-log figure grids.

## Data

The raw `.mp4` recordings are **not** part of this repository — only the analysis
code is hosted here. The recordings are large and are available on request. To run
the notebook, obtain the recordings and place them in local `recordings/` and
`recordings2/` folders following the layout in
[Expected data layout](#expected-data-layout).
