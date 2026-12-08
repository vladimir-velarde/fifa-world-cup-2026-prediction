# FIFA World Cup 2026: Predictive Analytics and Tournament Simulation

This project analyses historical international football results, compares machine-learning models for match outcomes, and uses Monte Carlo simulation to explore possible World Cup tournament scenarios. The work developed over two semesters, beginning in September 2025.

## Project contents

- `world_cup_2026_analysis.ipynb` — exploratory analysis, feature engineering, model evaluation, and tournament simulation.
- `world_cup_2026_portfolio_report.docx` — concise one-page overview of the project and headline findings.
- `world_cup_2026_detailed_portfolio_report.docx` — detailed portfolio report with methodology, results, discussion, and glossary.
- `all_matches.csv` — historical international match results used by the notebook.
- `data_sources.md` — dataset source and attribution notes.
- `requirements.txt` — Python dependencies.
- `model_comparison.png` — comparison of model accuracy and weighted F1.

## Model results

| Model | Accuracy | Weighted F1 |
|---|---:|---:|
| Logistic Regression | 63.08% | 63.36% |
| Random Forest | 61.95% | 62.40% |
| Gradient Boosting | 65.28% | 58.29% |

The evaluation uses a chronological 80/20 holdout, with the test period beginning after 15 November 2017. Logistic Regression was selected by weighted F1 on this same holdout, so its reported score may be optimistic. Draws were harder to predict than home or away wins.

## Method

The analysis builds team-history features in chronological order, using only information available before each match. It compares Logistic Regression, Random Forest, and Gradient Boosting. Random Forest hyperparameters are tuned using `TimeSeriesSplit` on the training data.

The tournament simulation runs 300 scenarios. It uses simplified group tie-break and knockout bracket rules, so its results are exploratory and should not be interpreted as calibrated forecasts.

## Running the analysis

Use Python 3.10 or later. Install dependencies with `pip install -r requirements.txt`, then open `world_cup_2026_analysis.ipynb`. Place `all_matches.csv` in the same folder.

## Data source

The match dataset is marked **CC0: Public Domain** on Kaggle. Source details and attribution are in `data_sources.md`.
