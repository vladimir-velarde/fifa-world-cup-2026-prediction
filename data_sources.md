# Data Sources and Attribution

## International football match results

**Dataset:** Updated International football matches since 1872  
**Publisher:** PataterieData  
**Source:** [Kaggle dataset page](https://www.kaggle.com/datasets/patateriedata/all-international-football-results)  
**License:** CC0: Public Domain, as listed on the Kaggle data card  
**Upstream source:** The data card states that the match data is mainly scraped from [eloratings.net](https://eloratings.net/).

The `all_matches.csv` file contains 51,491 international matches, dated from 30 November 1872 through 31 March 2026. Its columns are date, home team, away team, home score, away score, tournament, country, and neutral-site indicator.

## Tournament simulation

The notebook uses a 48-team, 12-group tournament setup. Group tie-breaks, third-place qualification, and knockout bracket routing are simplified, so simulated progression and winning probabilities are exploratory estimates.
