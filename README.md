# Evaluating Ocean Drift Prediction from Wind and Location Data

![Ocean Drift Prediction through wind and GPS data, using an active USV: the DataXplorer's 10 nm operating area off San Francisco, and the vessel](docs/5_Presentation_Jake_Rowan/intro_slide.png)

**We predict where a drifting ocean robot will be one hour from now, using only its GPS track and wind sensor. Our LSTM is off by a median of 213 m, 30% closer than assuming the last hour repeats.**

DataXplorer is an uncrewed surface vehicle (USV) that works as a weather station off Half Moon Bay, California. It spends about half its time drifting with the motor off and must stay within 10 nautical miles of its station, so pilots watch it and move it back. A reliable one-hour drift forecast would tell them when they actually need to step in.

From 94 days of the vessel's own 1-minute telemetry, we trained an **LSTM** and a **Transformer** on the last 60 minutes of movement and wind. We compared them with **persistence** (next hour = last hour) and **linear regression**, scoring all four on November data that no model saw until the final test.

| Finding | Evidence |
|---|---|
| The sequence models beat both baselines | LSTM median error **213 m** (−30% vs persistence); Transformer 90th percentile **387 m** (−32%) |
| Wind steers the drift but does not decide it | Drift follows the wind 20% of the time below 5 kn (chance level), 87% above 15 kn; wind explains about a quarter of the drift |
| The result does not depend on the learning rate | Both networks beat persistence at every rate from 10⁻⁴ to 3×10⁻³ |

SENG 474 course project, University of Victoria · [Final paper (PDF)](docs/4_Evaluation_Jake_Rowan/4_Evaluation_Jake_Rowan.pdf) · [Talk slides (PDF)](Ocean%20Drift%20Intro%20Slide%20Revised.pdf) · Run it all: `bash quickstart.sh`

## The task

**Input:** the last 60 minutes of a drifting USV, one row per minute, with four features: metres moved east, metres moved north, and the wind's push east and north.

**Output:** how far it will move east and north over the next 60 minutes. The predicted position is the current position plus that movement.

An example from the validation week, Oct 19 at 21:15. In the past hour the USV moved 774 m east and 555 m north, and it was slowing down.

| | Movement over the next hour (east, north) | Distance from the real position |
|---|---|---|
| Persistence (next hour = last hour) | (774, 555) m | 609 m |
| LSTM | (460, 353) m | 238 m |
| What really happened | (283, 194) m | |

The LSTM reads the hour minute by minute, so it notices the slowdown. Persistence assumes the last hour repeats.

## Dataset

The data was recorded aboard DataXplorer by Open Ocean Robotics at the site of NOAA buoy 46012. We exported only the channels the experiment needs: time, GPS position, wind speed and direction, and motor power. All of it is in [`data/`](data/).

| | |
|---|---|
| Deployments | 9 (Apr 17 – Nov 16, 2026) |
| Records (1 per minute) | 135,234 (93.9 days) |
| Missing values | 11.0% of records |
| Motor off | 50.3% of minutes |
| Valid drift minutes | 66,803 (46.4 days) |
| Samples (development / final test) | 30,303 / 3,920 |
| Drift speed (median) | 0.44 kn |
| Wind speed (mean / max) | 10.0 / 28.2 kn |
| Wind direction | 54% from the NW |

A minute counts as valid drift when the motor is off, the vessel moves slower than 3 kn (faster means a tow), and no value is missing after gaps of up to 5 minutes are filled. A sample is 120 valid minutes in a row: one hour of input, one hour of target.

**Splits.** Neighbouring samples overlap almost completely, so a random split would leak. We split by deployment, in time order:

- **Train:** April to Oct 13
- **Validation:** Oct 16–23, used for early stopping and for RQ3
- **Final test:** Nov 2–9 and Nov 11–16, scored once, after every setting was fixed

**Metric.** The endpoint error is the distance in metres between the predicted and the true position after 60 minutes. We report its median (a typical miss), its 90th percentile (a bad case, usable as a safety radius) and R², the share of the variation in movement that the model explains.

## Models

| Model | What it sees | How it predicts |
|---|---|---|
| No drift | nothing | The USV stays where it is (reference only) |
| Persistence | the last hour's total movement | The next hour repeats the last one |
| Linear regression | 6 numbers: past movement, current wind, mean wind (each east and north) | A leeway-style fit: past drift plus a linear push from the wind (scikit-learn) |
| LSTM | 60 one-minute steps of movement and wind | Reads the minutes in order, updating its memory at each step |
| Transformer | 60 one-minute steps of movement and wind | Uses attention to weigh every minute against every other |

Both networks have 2 layers of width 64 and are built in PyTorch. They train with Adam at a learning rate of 10⁻³ on the mean squared error, in batches of 256, for up to 80 epochs, and stop after 10 epochs without improvement. The epoch with the lowest validation error is kept. All runs use seed 0.

## Results

### RQ1: Do the sequence models beat the baselines?

Yes. Error after 60 minutes on the final test set (November):

| Model | Median (m) | 90th percentile (m) | R² |
|---|---|---|---|
| No drift | 747 | 1663 | −0.01 |
| Persistence | 305 | 572 | 0.87 |
| Linear regression | 269 | 476 | 0.90 |
| Linear regression without wind | 301 | 587 | 0.86 |
| **LSTM** | **213** | 433 | 0.92 |
| **Transformer** | 222 | **387** | **0.93** |

![Median and 90th-percentile error by model on the final test set](evaluation/results/comparison.png)

- Persistence alone more than halves the error of assuming no drift, because the current changes slowly.
- The sequence models see the drift turn or slow within the hour. Persistence assumes the hour repeats, and linear regression sees only the hour's totals.
- Linear regression beats persistence only because of its wind features. Without them it is no better.
- With one seed per model, the 9 m gap in median error between the LSTM and the Transformer may be noise.

### RQ2: How much does wind contribute?

Less than we expected. Share of time the USV drifts within ±45° of downwind, by wind speed:

| Wind | Drifts with the wind | Share of all minutes |
|---|---|---|
| 1–5 kn | 20% (chance level) | 19% |
| 5–10 kn | 45% | 55% |
| 10–15 kn | 64% | 23% |
| ≥ 15 kn | 87% | 3% |
| all | 47% | 100% |

![Drift along the wind against wind speed (a), and drift direction relative to the wind (b)](evaluation/results/linear_fits/60min-drift_vs_wind.png)

- **(a)** Drift along the wind grows by about 4.2% of the wind speed. That is close to the 1–4% windage that the operational drift model GNOME assumes. The scatter is wide (R² = 0.20).
- **(b)** In light wind (blue) the drift direction is almost uniform, so the current is in charge. In wind of 10 kn or more (orange) the drift lines up with the wind, on average about 20° to its right. Ekman drift predicts a turn to the right in the Northern Hemisphere.
- So the value of wind for prediction depends on the weather. Removing the wind features raises linear regression's median error from 269 to 301 m in windy November (73% of samples at 10 kn or more), but by only 2 m in the calmer validation week (34%).

**Past drift matters more than wind.** A linear fit that predicts the next hour's movement from the last hour's movement plus wind explains 82% of the variation (R² = 0.82) on its own training data. The next hour's drift is 0.84–0.92 of the last hour's, turned slightly clockwise. Past drift carries the current and tide without measuring them.

![Predicted against actual drift over the next 60 minutes, and the error distribution](evaluation/results/linear_fits/60min_drift_r2_0.82.png)

The fit gets weaker as the horizon grows (R² 0.93 at 1 min, 0.91 at 30 min). We use 60 minutes because a pilot needs about an hour of warning. These fits are scored on their own training data, so they are optimistic; the RQ1 table is the real test. Plots for other horizons and windows are in [`evaluation/results/linear_fits/`](evaluation/results/linear_fits/).

### RQ3: How sensitive are the networks to the learning rate?

Moderately, in opposite directions. Validation error, median / 90th percentile (m):

| Learning rate | 10⁻⁴ | 3×10⁻⁴ | 10⁻³ (default) | 3×10⁻³ |
|---|---|---|---|---|
| LSTM | 257 / 531 | 249 / 529 | 236 / 541 | **223 / 491** |
| Transformer | 249 / 516 | 252 / 513 | **241 / 513** | 267 / 529 |

- The LSTM improves steadily as the rate grows, so its best rate may lie above the range we tested.
- The Transformer is best at the default and worse at 3×10⁻³. Transformers are usually trained with a warm-up, and we used none.
- Both stay below persistence (294 m on validation) at every rate, so the RQ1 result holds across the whole range. Early stopping absorbs a slow start: a small rate only delays the best epoch.

**Limitations.** One vessel at one site, April to November: no winter data, no current measurements, and one training seed per network.

## Reproducing the results

You need Python 3.13 (other recent versions may work), `bash` (on Windows, Git Bash or WSL) and an internet connection the first time. No GPU is needed. The packages are pinned in `requirements.txt`.

```bash
git clone https://github.com/jakecush1/autonomous-pilot-ML.git
cd autonomous-pilot-ML
bash quickstart.sh
```

The first run creates a virtual environment in `.venv` and installs the packages. The script then runs every step in order, from the raw telemetry to the scores in `evaluation/results/`, in about 5 minutes on a laptop CPU. To use another Python, run for example `PYTHON=python3.12 bash quickstart.sh`.

| Step | What it runs | Output |
|---|---|---|
| `fits` | The linear fits behind RQ2: wind against drift (windows of 1, 30 and 60 min) and past drift + wind (horizons of 1, 30 and 60 min) | The R² of each fit; plots in `evaluation/results/linear_fits/` |
| `prep` | Cuts the telemetry into 60-minute motor-off samples | The number of samples in each split |
| `stats` | Dataset statistics | The dataset table above |
| `baselines` | No drift, persistence and linear regression (with and without wind) | Their validation and test errors |
| `lstm`, `transformer` | Trains and scores each network | Loss per epoch, then the errors; trained models go to `output/` |
| `compare` | Collects every score | The RQ1 table, `results.json` and `comparison.png` |
| `windbands` | Splits each model's test error by wind strength (below 10, 10–15, 15+ kn) | `evaluation/results/error_by_wind.json` |

To run only some steps, name them:

```bash
bash quickstart.sh fits              # only the linear fits
bash quickstart.sh prep lstm         # rebuild the samples, then train the LSTM
```

**RQ3.** Set `LR` in `src/models/nn_models.py` (default `1e-3`), then run `bash quickstart.sh lstm transformer`.

**One linear fit with your own horizon or window**, in minutes. Each script prints its fit, saves its plot and opens it in a window; close the window to finish.

```bash
source .venv/bin/activate
python src/linear_fits/drift_prediction.py 30   # past drift + wind -> movement over the next 30 min (default 60)
python src/linear_fits/drift_vs_wind.py 10      # wind -> drift speed and direction over 10 min (default 60)
```

**Location check (V1).** Our first version was a rule-based check of the USV's current position against the 10 nm limit. It asks for latitude, longitude and wind direction:

```bash
python src/location_check/location_check.py
```

## File structure

```
autonomous-pilot-ML/
├── README.md
├── requirements.txt                # the packages, pinned
├── quickstart.sh                   # one command: set up, then run everything
├── Ocean Drift Intro Slide Revised.pdf   # slides for the Milestone 5 talk
├── data/
│   ├── raw/                        # development set: seven deployments of 1-minute telemetry (Apr-Oct 2026)
│   ├── holdout/                    # final test set: Nov 2-9 and Nov 11-16
│   └── preprocessed/               # the 60-minute samples (made by the `prep` step)
├── src/
│   ├── main.py                     # runs every step, or the ones you name
│   ├── cmn/                        # shared: loading, cleaning, samples, splits, error in metres
│   ├── linear_fits/                # what drives the drift, and the effect of the horizon (RQ2)
│   ├── models/                     # persistence, linear regression, LSTM, transformer
│   ├── evaluate/                   # results table, chart, error by wind strength
│   └── location_check/             # V1: rule-based check of the current position
├── output/                         # trained LSTM and transformer
├── evaluation/
│   ├── results/                    # scores (results.json, error_by_wind.json), comparison chart, linear-fit plots
│   └── reports/                    # write-ups of the linear fits and of the model comparison
├── docs/
│   ├── 1_Proposal_Jake_Rowan/      # Milestone 1: proposal
│   ├── 2_Background_Jake_Rowan/    # Milestone 2: background and related work
│   ├── 3_Solution_Jake_Rowan/      # Milestone 3: proposed solution
│   ├── 4_Evaluation_Jake_Rowan/    # Milestone 4: evaluation (final paper)
│   ├── 5_Presentation_Jake_Rowan/  # Milestone 5: title slide as an image, for this README
│   ├── summaries/                  # notes on the papers we reviewed
│   ├── notes/                      # planning notes
│   └── examples/                   # course manuals and sample reports
└── legacy/                         # earlier work: the hourly drift model, templates, an earlier RQ3 on wind strength
```

## Milestones

- [x] Milestone 1: project proposal
- [x] Milestone 2: background and related work
- [x] V1 location check
- [x] Milestone 3: proposed solution (one-hour drift prediction)
- [x] Milestone 4: evaluation on the held-out November deployments
- [ ] Milestone 5: 3-minute talk ([slides](Ocean%20Drift%20Intro%20Slide%20Revised.pdf) in progress)

## Team

- Jake Cushway, University of Victoria
- Rowan Hall, University of Victoria

Individual contributions are tracked through assigned issues and commit history in this repository. AI use for Milestone 3 is declared in the report's footnote.

## Citation

```bibtex
@misc{cushway2026usvdrift,
  author = {Cushway, Jake and Hall, Rowan},
  title  = {Evaluating Ocean Drift Prediction from Wind and Location Data},
  year   = {2026},
  note   = {SENG 474 course project, University of Victoria},
  url    = {https://github.com/jakecush1/autonomous-pilot-ML}
}
```

## License

Released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
