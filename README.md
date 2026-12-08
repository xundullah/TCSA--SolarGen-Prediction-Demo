# Towards Reliable Solar Plant Generation Forecasting: Temporal Context Self-Attention Across Recurrent and Transformer Models

**Supplementary Material for Review**: code, curated artifacts, and interactive
dashboard supporting the manuscript submitted to *IEEE Transactions on Sustainable
Energy*.

| | |
|---|---|
| **Authors** | Shama Satter, Raihan Bin Mofidul, Mostafa Zaman Chowdhury, and Yeong Min Jang (corresponding author) |
| **Code repository** | https://github.com/xundullah/TCSA--SolarGen-Prediction-Demo |
| **Live dashboard** | https://xundullah.github.io/TCSA--SolarGen-Prediction-Demo/ |
| **Dashboard source** | `index.html` in this repository |

> This README is a guide to reusing the repository: where each figure, table, and
> evaluation of the manuscript is produced, how to run it, and which file it writes.
> The results themselves are those produced by the code and stored in `Export/` and
> `Sim/`.

## Contents

1. Overview
2. Code repository and live demo
3. Getting started: clone and set up the environment
4. Interactive Analytical Dashboard
5. Repository structure
6. Scope and correspondence with the manuscript
7. The proposed TCSA mechanism and the eight benchmarked models
8. Data description
9. Where each figure and table is produced, with the figures and Table II
10. Running the evaluation
11. Retraining the models
12. Data availability
13. Contact

---

## 1. Overview

This repository contains the complete research pipeline behind the **Temporal
Context Self-Attention (TCSA)** mechanism proposed in the manuscript, together
with the exported figures, metric tables, training histories, trained-model
checkpoints, and the web-based **Interactive Analytical Dashboard (IAD)** described
in Section IV-D. Every figure and table of the manuscript can be traced to the
notebook cell that produced it, and every reported metric can be recomputed from the
saved TCSA, MHSA, and baseline checkpoints without retraining.

---

## 2. Code repository and live demo

| Resource | Link | What it holds |
|---|---|---|
| Code repository | https://github.com/xundullah/TCSA--SolarGen-Prediction-Demo | This repository: notebooks, shared modules, data, checkpoints, exported artifacts, and dashboard source |
| Live dashboard | https://xundullah.github.io/TCSA--SolarGen-Prediction-Demo/ | The hosted IAD of Fig. 6, served from `index.html`; opens in any browser |

The code repository is also cited in the first-page footnote of the manuscript.

---

## 3. Getting started: clone and set up the environment

### 3.1 Clone

```bash
git clone https://github.com/xundullah/TCSA--SolarGen-Prediction-Demo.git
cd TCSA--SolarGen-Prediction-Demo
```

All notebooks are run **from inside `Code/`**: they address the data, checkpoints,
and outputs through relative paths such as `../Export/Data/Site-02/`, and import the
shared modules with `sys.path.append(os.path.abspath('..'))`.

### 3.2 Environments

Two environments are used, matching the ones the notebooks were run with.

| Environment | Used for | Python | Packages |
|---|---|---|---|
| **A: analysis** | `01` data preparation, `04` manuscript figures, Figs. 2–4 from the saved exports | 3.11 (any 3.9 or later works) | `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `joblib`, `jupyter` |
| **B: models** | `02` training, `03` evaluation from the checkpoints in `Export/Model/` | 3.9.13 | `tensorflow-gpu<2.10` (or `tensorflow<2.10` on CPU), `tensorflow-addons==0.19.0`, `numpy<2`, `scikit-learn==1.6.1`, `pandas`, `matplotlib`, `joblib`, `jupyter` |

```bash
# Environment A
python -m venv envA && source envA/bin/activate          # Windows: envA\Scripts\activate
pip install pandas numpy matplotlib scikit-learn joblib jupyter

# Environment B
py -3.9 -m venv envB && envB\Scripts\activate            # or: python3.9 -m venv envB
pip install "tensorflow-gpu<2.10" "tensorflow-addons==0.19.0" "numpy<2" \
            "scikit-learn==1.6.1" pandas matplotlib joblib jupyter
```

`tensorflow-addons` supplies the `MultiHeadAttention` layer stored inside the MHSA and
TCSA checkpoints, so Environment B is required to load them. The fitted scaler
`Export/Model/Site-02/scaler_Site_02.joblib` was saved with scikit-learn 1.6.1.

Start Jupyter from the repository root and open the notebooks in `Code/`:

```bash
jupyter notebook
```

---

## 4. Interactive Analytical Dashboard

**Open https://xundullah.github.io/TCSA--SolarGen-Prediction-Demo/** in any browser.
It runs immediately, with no installation.

This is the IAD of **Fig. 6** in the manuscript. It replays the day-ahead
predictions of the proposed TCSA variants against their baseline and MHSA
counterparts and the measured generation, hour by hour, over the 144-hour replay
horizon, for each of the three solar plants and each architecture group. The panels
correspond to those of Fig. 6:

- **(a) Simulation setup**: selection of the Solar Plant (SP) and the architecture
  group, with play, step, next-peak, and speed controls.
- **(b) System log**: operational events, including sunrise infeed onset, sunset
  cessation, and the daily generation peak with the corresponding TCSA deviation.
- **(c) Data log**: the current-hour measured output alongside the baseline, MHSA,
  and TCSA predictions.
- **(d) Prediction-versus-actual chart**: hour-by-hour traces, with not-yet-played
  hours dimmed.
- **(e) Live cumulative error**: MAE, RMSE, and R² of the proposed TCSA model over
  the hours played so far.

The dashboard also shows the single-line diagram of Fig. 1, in which each component
reports its parameters interactively, and the test-set evaluation table read from
`Sim/Site-02/AllPlants-Metrics.csv`.

### Running `index.html` locally

`index.html` reads the CSVs in `Sim/Site-02/` at run time, so it can also be pointed
at CSVs regenerated by the pipeline (Section 10.3). Two ways to open it from a local
clone:

- **Serve the folder over HTTP**: run `python -m http.server` in the repository root
  and browse to the address it prints. The dashboard then loads `Sim/Site-02/`
  automatically.
- **Open it directly and load the files**: browsers block a page opened from
  `file://` from reading other local files, so the page shows a notice with a
  **Browse** control. Select the three `SolarPlant#_Predictions.csv` files and
  `AllPlants-Metrics.csv` in `Sim/Site-02/`.

---

## 5. Repository structure

```
Code/                             Research pipeline notebooks (run from inside Code/)
  01. Site02_DataPreparation.ipynb    DE layer: loading, scaling, chronological
                                      split, Fig. 2
  02. Site02_ModelDevelopment.ipynb   FMA layer: trains 8 models x 3 plants
  03. Site02_ResultAnalysis.ipynb     FEV layer: evaluation from the checkpoints,
                                      Figs. 3-5, Table II, dashboard CSVs
  04. Manuscript_Figures.ipynb        Figs. 1 and 6 at IEEE print size

Library/                          Shared modules imported by the notebooks
  dataProcessing.py                 Harmonic-climatology fill (meteorological variables),
                                      diurnal-bootstrap fill (PV power)
  dataAnalysis.py                   Diurnal-pattern figure, isolated-spike removal
  modelDevelopment.py               make_windows, split_train_val, evaluate_model,
                                      training-history save/load and loss plots
  modelEvaluation.py                Learning-curve grid, prediction comparison,
                                      metric summary, metrics CSV export

Export/
  Data/Site#02_Data.gzip            Pre-processed hourly site record (pipeline input)
  Data/Site-02/                     Scaled train/test sets per plant, metric CSVs
  Figure/Site-02/                   Figures (vector PDF + 600 dpi PNG)
  Figure/Site-02/LnC/               One learning-curve figure per plant and model
  History/Site-02/                  Per-model training histories (JSON + PKL)
  Model/Site-02/                    Best-epoch Keras checkpoints (PV#_model_*.h5)
                                      and the fitted scaler (scaler_Site_02.joblib)

Sim/Site-02/                      CSVs replayed by the dashboard
  SolarPlant1/2/3_Predictions.csv   Measured output and all 8 model forecasts (kW)
  AllPlants-Metrics.csv             Test-set metrics of every SP-model pairing
  AllPlants-TCSA-Improvement.csv    TCSA improvement over the family reference

index.html                        IAD / SPFS dashboard (served as the live demo)
README.md / README.pdf            This guide
```

---

## 6. Scope and correspondence with the manuscript

The manuscript is organized around three domains; this repository follows the same
organization.

| Manuscript domain | Manuscript modules | Where it lives in this repository |
|---|---|---|
| **DE**: Data Engineering (Sec. III-A, Algorithm 1) | RHD, HDF, DCI | `Code/01. Site02_DataPreparation.ipynb`, `Library/dataProcessing.py`, `Library/dataAnalysis.py` |
| **FMA**: Forecasting Model Architecture (Sec. III-B, Algorithms 2–3) | RSN family, TEN family | `Code/02. Site02_ModelDevelopment.ipynb`, `Library/modelDevelopment.py` |
| **FEV**: Forecast Evaluation & Visualization (Sec. IV) | MPV, DHF, IAD | `Code/03. Site02_ResultAnalysis.ipynb`, `Library/modelEvaluation.py`, `index.html` |

### Naming map

Internal identifiers in the code predate the manuscript notation. The
correspondence is:

| In this repository | In the manuscript |
|---|---|
| `Site-02`, `Site#02` | The site in Gyeongju-si, Gyeongsangbuk-do, South Korea (Sec. II) |
| `PV1`, `SolarPlant1`, plant `...G0001` | Solar Plant I (SP 1) |
| `PV2`, `SolarPlant2`, plant `...G0003` | Solar Plant II (SP 2) |
| `PV3`, `SolarPlant3`, plant `...G0004` | Solar Plant III (SP 3) |
| Station `...G4001` | The co-located weather station (Sec. II) |
| `PkW`, `P_kW` | Plant output `P_pv^SP` in kW |
| `Base` / `MHSA` / `TCSA` | Variant `ζ ∈ {Base, MHSA, TCSA}` of (4) and (5) |
| `baseline` / `typical` / `proposed` (notebook variables) | Baseline / MHSA / TCSA variant |
| `skill score` | Prediction Skill (PS) of (6) |

---

## 7. The proposed TCSA mechanism and the eight benchmarked models

The proposed **TCSA** mechanism is applied to two model families, Recurrent Sequence
Networks (RSN) and Transformer Encoder Networks (TEN), and compared against the
baseline and conventional multi-head self-attention (MHSA) counterparts of each
group under a common experimental setting. All models share the Day-Ahead Hourly
Forecasting (DHF) task: a 168-hour (one-week) input window of plant output plus six
meteorological variables, mapped to the next 24 hourly outputs.

| Group | TCSA (proposed) | MHSA (conventional) | Baseline |
|---|---|---|---|
| LSTM (RSN) | TCSA-LSTM | MHSA-LSTM | LSTM |
| GRU (RSN) | TCSA-GRU | MHSA-GRU | GRU |
| Transformer (TEN) | TCSA-Transformer | MHSA-Transformer (family reference) | — |

In the TCSA variants, multi-head self-attention extracts long-range temporal context
from the stacked sequence encoder, and a downstream sequence layer re-encodes the
attended sequence before the forecasting projection; the MHSA variants pool the
attention output directly. The layer definitions are in the training cells of
`02. Site02_ModelDevelopment.ipynb` (for example, the cell under
"**PV1:** Training **TCSA-LSTM** Model").

The Transformer group has no plain baseline, since its encoder is already
attention-based; the MHSA variant therefore serves as its family reference for the
Prediction Skill (PS) computation. Every model is trained and evaluated
independently for each of the three plants, giving 24 SP–model pairings.

---

## 8. Data description

| Item | Description |
|---|---|
| Site | Three operational solar plants (100 kW maximum capacity each) and their co-located weather station in Gyeongju-si, Gyeongsangbuk-do, South Korea |
| Period | Hourly records from January 2021 to 14 June 2026 |
| Target | Plant output `P_kW` (kW) of each solar plant |
| Meteorological inputs | Ambient temperature, relative humidity, wind speed, rainfall, vapor density, and atmospheric pressure. The meteorological data are gathered through sensors installed locally at the solar plants. |
| Split | Chronological at 31 May 2026: training partition up to that date, test partition the following two weeks |
| Windowing | 168-hour input window, 24-hour forecast horizon, stride 1; the last 20% of training windows form the validation set, separated by a 192-hour gap |
| Pipeline input | `Export/Data/Site#02_Data.gzip`: the pre-processed, gap-free hourly record |
| Scaled sets | `Export/Data/Site-02/Site_02_PV#_Scaled_Train.csv` / `_Test.csv`, columns `DT, P_kW, T_env_C, H_env_%, V_wind_m/s, P_rain_mm/h, D_env_g/m^3, P_atm_hPa` (Min–Max scaled) |
| Dashboard replay | `Sim/Site-02/SolarPlant#_Predictions.csv`, columns `Timestamp, Actual_kW` and one column per model, in kW |

---

## 9. Where each figure and table is produced, with the figures and Table II

Run the notebook named in each row from inside `Code/`. Every figure is written as
vector PDF and 600 dpi PNG to `Export/Figure/Site-02/`.

| Manuscript item | Notebook and cell | Function | Needs | Writes |
|---|---|---|---|---|
| **Fig. 1**: single-line diagram | `04. Manuscript_Figures.ipynb`, section "Fig. 1" | `fig_system_architecture()` | Environment A | `1. System Architecture (SLD).pdf` / `.png` |
| **Fig. 2**: diurnal characteristics | `01. Site02_DataPreparation.ipynb`, cell calling `plot_diurnal_patterns(Site_02, ...)` | `dataAnalysis.plot_diurnal_patterns` | Environment A, `Export/Data/Site#02_Data.gzip` | `diurnal_patterns.pdf` / `.png` |
| **Fig. 3**: learning curves, 3 plants × 8 models | `03. Site02_ResultAnalysis.ipynb`, section "Perfection in Model Training" | `modelEvaluation.plot_learning_curves_grid` | Environment A, `Export/History/Site-02/` | `LearningCurves-Grid-AllModels-AllPlants.pdf` / `.png` |
| **Fig. 4**: metric summary with TCSA improvement | `03. Site02_ResultAnalysis.ipynb`, cell calling `plot_metric_summary(metrics=met, ...)` | `modelEvaluation.plot_metric_summary` | the `met` dict from Fig. 5, or offline the metrics CSV (Section 10.2) | `MetricSummary-PkW-AllPlants.pdf` / `.png`, `Export/Data/Site-02/MetricSummary-PkW-AllPlants-TCSA-Improvement.csv`, `Sim/Site-02/AllPlants-TCSA-Improvement.csv` |
| **Fig. 5**: forecast traces versus measured generation | `03. Site02_ResultAnalysis.ipynb`, cell calling `plot_prediction_comparison(models_by_plant, ...)` | `modelEvaluation.plot_prediction_comparison` | Environment B, checkpoints in `Export/Model/Site-02/` | `PredictionComparison-PkW-AllPlants.pdf` / `.png` |
| **Table II**: test-set performance of all models | same cell as Fig. 5 | `modelEvaluation.plot_prediction_comparison` | Environment B, checkpoints | `Export/Data/Site-02/PredictionComparison-PkW-AllPlants-Metrics.csv`, `Sim/Site-02/AllPlants-Metrics.csv`, and the per-metric tables printed below the cell |
| **Fig. 6**: Interactive Analytical Dashboard, panels (a)–(e) | `04. Manuscript_Figures.ipynb`, section "Fig. 6" | `fig_dashboard()` | Environment A, `Sim/Site-02/SolarPlant2_Predictions.csv` | `6. Interactive Analytical Dashboard.pdf` / `.png`; live version: `index.html` |
| Dashboard replay data | `03. Site02_ResultAnalysis.ipynb`, cell `generate_prediction_csvs.py` | `main(models_by_plant, ...)` | Environment B, checkpoints | `Sim/Site-02/SolarPlant1/2/3_Predictions.csv` |
| **Table I**: comparison with related studies | literature review in the manuscript | — | — | — |

Fig. 6 is drawn in `04` at the dashboard state given in its first cell,
`PLANT, FAMILY, HOUR = 2, "LSTM", 79`: Solar Plant II, the LSTM group (TCSA-LSTM
against MHSA-LSTM and LSTM), replay hour 79. Changing these three values draws the
same view for any plant, group, and hour.

### 9.1 Figures in this repository

The figures below are the files already in `Export/Figure/Site-02/`, as produced by
the notebooks listed above. Fig. 1 and the print version of Fig. 6 are written to the
same folder when `04. Manuscript_Figures.ipynb` is run.

**Fig. 2**: diurnal characteristics of the site dataset (`diurnal_patterns.png`).

![Fig. 2: diurnal characteristics of the site dataset](Export/Figure/Site-02/diurnal_patterns.png)

**Fig. 3**: training and validation learning curves of the eight models on the three
plants (`LearningCurves-Grid-AllModels-AllPlants.png`).

![Fig. 3: training and validation learning curves](Export/Figure/Site-02/LearningCurves-Grid-AllModels-AllPlants.png)

**Fig. 4**: test-set performance metrics with the TCSA improvement over the family
reference (`MetricSummary-PkW-AllPlants.png`).

![Fig. 4: test-set metric summary with TCSA improvement](Export/Figure/Site-02/MetricSummary-PkW-AllPlants.png)

**Fig. 5**: hourly day-ahead forecast traces versus measured generation
(`PredictionComparison-PkW-AllPlants.png`).

![Fig. 5: hourly day-ahead forecast traces versus measured generation](Export/Figure/Site-02/PredictionComparison-PkW-AllPlants.png)

**Fig. 6**: Interactive Analytical Dashboard (`Interactive Analytical Dashboard.png`).

![Fig. 6: Interactive Analytical Dashboard](Export/Figure/Site-02/Interactive%20Analytical%20Dashboard.png)

### 9.2 Table II: test-set performance comparison of all models across the three solar plants

Values from `Export/Data/Site-02/PredictionComparison-PkW-AllPlants-Metrics.csv`,
written by `plot_prediction_comparison` in `03. Site02_ResultAnalysis.ipynb`.

| Plant | Model | MAE (kW) | RMSE (kW) | rRMSE (%) | R² (%) | PS (%) | ETP (ms) | Params (k) |
|:---:|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Solar Plant I | LSTM | 5.94 | 10.03 | 50.67 | 83.91 | -- | 1.70 | 151.9 |
|  | MHSA-LSTM | 5.79 | 9.90 | 49.99 | 84.33 | 1.33 | 0.74 | 201.1 |
|  | **TCSA-LSTM** | **4.74** | **8.43** | **42.58** | **88.63** | **15.95** | 0.66 | 262.5 |
|  | GRU | 5.55 | 9.76 | 49.27 | 84.78 | -- | 0.61 | 114.9 |
|  | MHSA-GRU | 5.51 | 9.47 | 47.83 | 85.66 | 2.93 | 0.62 | 164.1 |
|  | **TCSA-GRU** | **5.08** | **9.04** | **45.67** | **86.93** | **7.32** | 0.65 | 225.6 |
|  | MHSA-Transformer | 5.74 | 9.83 | 49.66 | 84.54 | -- | 0.29 | 116.1 |
|  | **TCSA-Transformer** | **5.62** | **9.79** | **49.43** | **84.68** | **0.46** | 0.29 | 165.3 |
| Solar Plant II | LSTM | 6.95 | 10.94 | 53.66 | 81.03 | -- | 0.65 | 151.9 |
|  | MHSA-LSTM | 6.43 | 10.48 | 51.39 | 82.60 | 4.23 | 0.69 | 201.1 |
|  | **TCSA-LSTM** | **4.96** | **8.74** | **42.85** | **87.91** | **20.15** | 0.63 | 262.5 |
|  | GRU | 6.31 | 10.40 | 51.00 | 82.87 | -- | 0.60 | 114.9 |
|  | MHSA-GRU | 5.65 | 9.27 | 45.46 | 86.39 | 10.86 | 0.68 | 164.1 |
|  | **TCSA-GRU** | **5.24** | **9.10** | **44.62** | **86.88** | **12.50** | 0.63 | 225.6 |
|  | MHSA-Transformer | 6.42 | 11.44 | 56.10 | 79.27 | -- | 0.28 | 116.1 |
|  | **TCSA-Transformer** | **5.89** | **10.00** | **49.05** | **84.15** | **12.57** | 0.28 | 165.3 |
| Solar Plant III | LSTM | 6.68 | 10.91 | 49.79 | 83.31 | -- | 0.63 | 151.9 |
|  | MHSA-LSTM | 6.13 | 10.03 | 45.79 | 85.89 | 8.04 | 0.66 | 201.1 |
|  | **TCSA-LSTM** | **5.32** | **9.22** | **42.07** | **88.09** | **15.50** | 0.66 | 262.5 |
|  | GRU | 6.18 | 10.43 | 47.60 | 84.75 | -- | 0.60 | 114.9 |
|  | MHSA-GRU | 5.90 | 9.74 | 44.45 | 86.71 | 6.62 | 0.62 | 164.1 |
|  | **TCSA-GRU** | **5.51** | **9.46** | **43.17** | **87.46** | **9.30** | 0.63 | 225.6 |
|  | MHSA-Transformer | 5.73 | 9.67 | 44.14 | 86.88 | -- | 0.27 | 116.1 |
|  | **TCSA-Transformer** | **5.62** | **9.57** | **43.65** | **87.18** | **1.12** | 0.31 | 165.3 |

**Note:** PS is reported relative to the family reference ("--" marks the reference
itself); ETP denotes the Execution Time for Prediction per 24-hour forecast window.
Params gives the trainable parameters of each model. The proposed TCSA model of each
family group is highlighted in bold.

---

## 10. Running the evaluation

### 10.1 From the saved checkpoints (no retraining)

`03. Site02_ResultAnalysis.ipynb` evaluates all 24 SP–model pairings from the
best-epoch checkpoints in `Export/Model/Site-02/`. In Environment B, run its cells in
order:

1. **Getting Datasets**: loads `Export/Data/Site-02/Site_02_PV#_Scaled_Test.csv` and
   windows each plant with `make_windows(..., input_len=168, output_len=24, stride=1)`.
2. **Model loading cell**: loads the 24 checkpoints with `load_model`, including the
   `PositionalEncoding` custom layer for the Transformer models, and the scaler
   `scaler_Site_02.joblib` used to return the forecasts to kW.
3. **`plot_prediction_comparison(...)`**: predicts every test window, inverts the
   scaling, and computes MAE, MSE, RMSE, R², rRMSE, PS, and ETP for every pairing over
   the full test set. It prints one table per metric below the cell and writes the
   metrics CSV listed in Section 9.
4. **`plot_metric_summary(metrics=met)`**: TCSA improvement over the family reference
   (Fig. 4).
5. **`generate_prediction_csvs.py`** cell: the dashboard replay CSVs.

The metrics are defined in `Library/modelEvaluation.py` (`_metrics`): MAE, MSE, RMSE
and R² on the forecasts in kW, rRMSE as RMSE divided by the mean measured output, and
PS as the rRMSE reduction relative to the family reference (baseline for LSTM and
GRU, MHSA for the Transformer). ETP is the wall-clock time of `predict()` per
24-hour forecast window.

To evaluate a single checkpoint, for example TCSA-LSTM on Solar Plant I:

```python
import sys, os; sys.path.append(os.path.abspath('..'))      # run from Code/
import joblib, pandas as pd
from keras.models import load_model
from Library.modelDevelopment import make_windows, evaluate_model

test   = pd.read_csv('../Export/Data/Site-02/Site_02_PV1_Scaled_Test.csv',
                     index_col=0, parse_dates=True)
X, y   = make_windows(test, input_len=168, output_len=24, stride=1)
model  = load_model('../Export/Model/Site-02/PV1_model_TCSA_LSTM.h5')
scaler = joblib.load('../Export/Model/Site-02/scaler_Site_02.joblib')
metrics, forecasts = evaluate_model('TCSA-LSTM', model, scaler, X, y)
print(metrics)                     # MAE, MSE, RMSE (kW) and R2
```

Checkpoints follow the pattern `PV{plant}_model_{variant}.h5`, with `variant` one of
`TCSA_LSTM`, `MHSA_LSTM`, `LSTM`, `TCSA_GRU`, `MHSA_GRU`, `GRU`, `TCSA_Transformer`,
and `MHSA_Transformer`. The two Transformer variants need
`custom_objects={'PositionalEncoding': PositionalEncoding}`, with the class defined
as in the model-loading cell of `03`.

### 10.2 From the exported metrics (no TensorFlow)

Fig. 4 and the TCSA improvement table can be regenerated in Environment A directly
from the exported metrics, without loading any model:

```python
import sys, os; sys.path.append(os.path.abspath('..'))      # run from Code/
from Library.modelEvaluation import plot_metric_summary

fig, imp = plot_metric_summary(
    csv_path='../Export/Data/Site-02/PredictionComparison-PkW-AllPlants-Metrics.csv',
    figsize=(7.4, 5.6), show_title=False)
```

This writes the Fig. 4 PDF/PNG and the improvement CSVs listed in Section 9 and
prints the improvement per plant and group.

### 10.3 Dashboard replay data

The `generate_prediction_csvs.py` cell at the end of `03` writes
`Sim/Site-02/SolarPlant#_Predictions.csv`: for each plant, the measured output and
the forecasts of all eight models in kW, built from the non-overlapping 24-hour
forecast windows of the test partition, which together form the 144-hour replay
horizon. The dashboard and the Fig. 6 cell of `04` read these files.

---

## 11. Retraining the models

`02. Site02_ModelDevelopment.ipynb` retrains all eight models for each plant in
Environment B. For each plant (sections "Working with PV-1", "PV-2", "PV-3") it:

1. windows the training partition with `make_windows(..., 168, 24, stride=1)` and
   splits it with `split_train_val(X, y, val_frac=0.20, gap=168+24)`;
2. builds each model in its "Training ... Model" cell, compiles it with the Adam
   optimizer and MSE loss, and fits it with `batch_size=1024`, up to 1000 epochs,
   early stopping with a patience of 20 epochs, and `ModelCheckpoint` keeping the
   best-validation weights;
3. saves the checkpoint to `Export/Model/Site-02/PV#_model_*.h5` and the training
   history to `Export/History/Site-02/`, and plots the learning curve as
   `Export/Figure/Site-02/LearningCurve-{model} Model for SolarPlant-{plant} (Gyeongju).pdf`.

Retraining overwrites the checkpoints and histories in `Export/`; afterwards, rerun
`03` (Section 10.1) to regenerate Figs. 3–5, Table II, and the dashboard CSVs.

`01. Site02_DataPreparation.ipynb` (Environment A) rebuilds the scaled
training and test sets and the scaler from `Export/Data/Site#02_Data.gzip`, and draws
Fig. 2. The gap-reconstruction routines of (1), the harmonic-climatology fill for the
meteorological variables and the diurnal bootstrap for PV power, are
`fix_env_nans` and `fix_pv_nans` in `Library/dataProcessing.py`.

---

## 12. Data availability

The raw operational archives are retrieved from the plant operator's SQL database
through the connection descriptor of Algorithm 1 and are not redistributed here.
The pre-processed hourly record that feeds the published pipeline is included as
`Export/Data/Site#02_Data.gzip`, so the DE, FMA, and FEV layers are reproducible
end to end from this repository alone.

---

## 13. Contact

**Yeong Min Jang** (corresponding author), Department of Electronics Engineering,
Kookmin University, Seoul, Republic of Korea. E-mail: yjang@kookmin.ac.kr
