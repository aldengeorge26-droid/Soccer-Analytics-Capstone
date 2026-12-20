# What Makes a Good Shot

![StatsBomb logo](images/statsbomb_logo.png)

**Data source:** [StatsBomb Open Data](https://github.com/hudl/open-data). All event data used in this project comes from StatsBomb.

This is the DSE6311 capstone project for team_beta: Alden George, Brian D'Alelio, Brian Quevillon and Anthony Dominici.

## About the project

A soccer club wants to improve its offense by understanding why some shots are better than others. We are building an expected goals (xG) model, which gives each shot a probability of becoming a goal based on things like where it was taken, the angle to goal, where the goalkeeper and defenders were standing, and how the chance was created. The coaching staff can use the model to see which kinds of chances are worth creating, and to find players who finish better or worse than the quality of their chances would suggest.

## Data

We use the StatsBomb open event data for the big four men's leagues in the 2015/16 season (Premier League, La Liga, Ligue 1 and Serie A). This is the one slice of the open data where every match of a full league season is included, so it gives us a fair picture of each league instead of just one team.

After cleaning, the analysis table has **37,443 shots and 3,553 goals**, a goal rate of about 9.5%. The target variable is `is_goal`. A few notes on what we removed:

- **Penalties** were removed because about 75% are scored compared with about 9.5% of other shots, so including them would throw off the model.
- Shots with no goalkeeper in the freeze frame and shots taken directly from corners were removed.
- Six shots with a broken link to the pass that set them up were removed in `initial_eda_02.ipynb`.

All distances in this project are in StatsBomb **coordinate units**. The pitch is 120 by 80 units, and the center of the goal is at (120, 40).

`shot_statsbomb_xg` is StatsBomb's own xG value. We keep it only as a reference point to compare our models against. It is never used as a predictor.

The raw data and the prepared CSV files are not stored in this repo (`data/` and `output/` are in `.gitignore`). See "How to run" below for how to rebuild them.

## Notebooks, in order

| Notebook | What it does |
|---|---|
| `load_statsbomb_data_01.ipynb` | Loads the StatsBomb competitions, matches and events JSON files, flattens them, and saves every men's shot to `output/processed_data/shots.csv`. |
| `initial_eda_02.ipynb` | Picks the big-4 2015/16 slice, cleans the shots, builds the distance, angle, goalkeeper and freeze-frame features, adds the pass receipt features, and saves `output/initial_eda_receipt_features.csv`. Every later notebook reads this file. |
| `initial_eda_03.ipynb` | Checks for outliers. It found no data errors, only real but unusual plays (like long-range shots or a keeper far off his line), and saves the flags to `output/initial_eda_03_outlier_flags.csv`. |
| `pre_processing_04.ipynb` | Splits the data by date (training is every match before April 2, 2016), sets up the time-based cross-validation folds, and checks for leakage. |
| `EDA_unsupervised_05.ipynb` | More EDA on the training shots, plus PCA and k-means clustering to look for shot types. Saves charts to `output/charts/`. |
| `Baseline Models Report/baseline_models_06.ipynb` | Fits the baseline models: a constant goal rate, Model A (distance and angle only), and a full logistic regression. Compares them with StatsBomb xG using log loss and AUC. |
| `supervised learning/supervised_models_07.ipynb` | Fits the staged logistic regression models (A to D) and a tuned random forest on the same time-based folds, compares them, and scores the selected Model D once on the held-out test matches. |

`Graph Code/proposal_graphs.py` makes the figures used in the project proposal.

## Reports and other folders

| Folder or file | Contents |
|---|---|
| `docs/` | Project charter (Markdown and PDF) |
| `Proposals/` | Project proposal drafts and the finalized proposal |
| `Finalized_Project_Proposal-shortened.docx` | Shortened version of the proposal |
| `Preprocessing & Leakage Prevention Report/` | Preprocessing and leakage prevention report |
| `EDA & Unsupervised Learning Report/` | EDA and unsupervised learning report |
| `Baseline Models Report/` | Baseline models notebook, report and its figures |
| `README - Prepared Shots Data.md` | Notes on the prepared shots CSV and the expected row counts |
| `Stand Up Meeting Notes/` | Notes from team stand-up meetings |
| `images/` | StatsBomb logo |
| `Final Report Sections/` | Final written report (Markdown and PDF) and its figures |

## Results

Mean validation results across the five time-based cross-validation folds (lower log loss is better):

| Model | Log loss | AUC |
|---|---|---|
| Constant goal rate | 0.3144 | |
| Model A (distance and angle) | 0.2756 | 0.753 |
| Model D (full logistic regression) | 0.2507 | 0.812 |
| Random forest | 0.2518 | 0.809 |
| StatsBomb xG (reference point only) | 0.2462 | 0.820 |

Model D was selected and scored once on the 7,548 held-out test shots from matches played on or after April 2, 2016:

| Model | Log loss | Brier score | AUC |
|---|---|---|---|
| Model A (distance and angle) | 0.2901 | 0.0834 | 0.753 |
| Model D (full logistic regression) | 0.2673 | 0.0768 | 0.800 |

See the final report in `Final Report Sections/` for the full results.

## How to run

1. Download the StatsBomb open data from https://github.com/hudl/open-data and copy its `data` folder into the root of this repo, so you have `data/competitions.json`, `data/matches/` and `data/events/`.
2. Install Python 3 with these packages: pandas, numpy, matplotlib, scikit-learn, statsmodels and shapely. Jupyter is needed to open the notebooks.
3. Make two folders in the repo root: `output/processed_data/` and `output/charts/`. Notebooks 01 and 05 save files there but do not create the folders on their own.
4. Open the notebooks from the repo root and run them in order, starting with `load_statsbomb_data_01.ipynb`. All file paths are relative to the repo root, except `Baseline Models Report/baseline_models_06.ipynb`, which uses paths relative to its own folder (it reads from `../output/`).

If everything ran correctly, `output/initial_eda_receipt_features.csv` should have 37,443 rows.

## Credit

This project uses data from StatsBomb. Thanks to StatsBomb (now part of Hudl) for making their data free to use. Please follow their [user agreement](https://github.com/hudl/open-data/blob/master/LICENSE.pdf) if you use the data.
