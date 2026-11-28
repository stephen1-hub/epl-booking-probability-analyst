
# EPL Booking Probability Analyst

## Project overview

This project builds a player-level model to estimate the probability of a footballer receiving a yellow card in an English Premier League (EPL) match.

The notebook collects historical match and player information, engineers features from each player’s previous appearances, and trains a Logistic Regression model to produce booking-probability estimates.

## Data source and coverage

- **Source:** FotMob API, accessed using Python `requests`
- **Competition:** English Premier League
- **Seasons included:** 2023/24, 2024/25, 2025/26, and 2026/27
- **Data used:** Completed matches and player-level appearance records

The notebook’s current data snapshot contains 1,251 completed matches, including 111 from the 2026/27 season.

## Features

The model uses the following information available before a player’s current appearance:

- Yellow cards across the player’s previous five appearances
- Mean fouls committed across the previous five appearances
- Mean minutes played across the previous five appearances
- Number of previous appearances
- Days since the player’s previous appearance
- Squad status (starter or substitute)

Historical features are shifted so that the current appearance is not included in its own predictors.

## Modeling approach

The notebook uses a **Logistic Regression** pipeline with numeric preprocessing and one-hot encoding for squad status.

The data is split chronologically by season:

| Dataset | Seasons |
|---|---|
| Training | 2023/24 and 2024/25 |
| Validation | 2025/26 |
| Held-out test | 2026/27 |

An unweighted Logistic Regression model is used for the reported probability results. A class-weighted version is also evaluated for comparison.

## Held-out test results

Reported results for the unweighted model on the 2026/27 test data:

| Metric | Result |
|---|---:|
| ROC-AUC | 0.7038 |
| PR-AUC | 0.1801 |
| Brier score | 0.0856 |

These are initial results on the available test-season data, not a guarantee of future performance. The notebook also includes player-ranking and shortlist analysis.

## Notebook

- [`EPL_Booking_Probability_Analyst.ipynb`](EPL_Booking_Probability_Analyst.ipynb) — data extraction, feature engineering, model training, evaluation, and fixture-level prediction workflow.

[Open the notebook in Google Colab](https://colab.research.google.com/github/stephen1-hub/epl-booking-probability-analyst/blob/main/EPL_Booking_Probability_Analyst.ipynb)

## How to run

1. Open the notebook in Google Colab.
2. Run the cells in order.
3. Allow the notebook to retrieve the required data from FotMob.
4. Review the evaluation results before using the fixture-level prediction workflow.

## Limitations and responsible use

- Predictions are model estimates, not certainties.
- Performance may change as more matches are added and the model is tested on additional seasons.
- Fixture-specific lineups should be verified before generating a forecast.
- The notebook currently contains a manually transcribed fixture example. Review that example and its lineup details before treating it as a real match analysis.

This project is for learning and analytical exploration. It should not be treated as betting advice.
