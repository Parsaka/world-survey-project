# Political Trust in the World Values Survey

How are cultural and societal values related to trust in political institutions? A cross-country case study on the World Values Survey (WVS).
Case Studies course, TU Dortmund.

**Project page:** https://parsa-kamali.de/projects/world-value-survey.php

## What the analysis does
- Preprocesses WVS wave 7 survey data.
- Answers three research questions (RQ1–RQ3) with ordinal regression (cumulative link models).
- Explores trends across waves (time series).
- Bonus: k-means and hierarchical clustering of countries.

## Repository contents
| File | Description |
|---|---|
| `filtered_wave_7_final.ipynb` | Data filtering and preprocessing |
| `RQ1_Analysis.ipynb`, `RQ2_Analysis.ipynb`, `RQ3_Analysis.ipynb` / `.Rmd` | Analysis per research question |
| `Exp_RQ*_latest.ipynb` | Exploratory analysis per research question |
| `ordinal-logistics.ipynb` | Ordinal regression models |
| `WVS.R`, `WVS-trend.R` | R scripts for models and trends |
| `k-means.ipynb`, `hierar.ipynb`, `BONUS_Analysis.ipynb` | Clustering (bonus) |

## Tech stack
Python, R, pandas, statsmodels (OrderedModel), R `ordinal` and `MASS`, scikit-learn, kmodes

## Data
WVS data is available from https://www.worldvaluessurvey.org and is not included here.
