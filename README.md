# NBA Game Outcome Prediction (Ridge)

Predicts NBA game outcomes from a single CSV using a simple ML baseline (**Ridge classification**).

## Requirements
- `pandas`  
- *(Optional)* `scikit-learn` — only if you want to **retrain** the Ridge model

## Data
- `data/nba_games.csv` — one row per game (date, home/away teams, scores/winner label)

## Quick Start

pip install pandas           # add scikit-learn if you plan to retrain
# Open the provided notebook/script, set the path to data/nba_games.csv, and run.

## Results
achieved a 63% accurate model at predicting future games in this dataset using past data


