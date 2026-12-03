# open-data-etl-tom

# Open Data ETL Mini-Project: English Premier League Match Summary

## Data Source
- **Dataset:** English Premier League match results (`results_2627.csv`) from the public [`open-matchday`](https://github.com/oladeeayo/open-matchday) repository (`data/ENG_1_premier-league/results_2627.csv`).
- **Access:** Open CSV loaded directly into `pandas` with no API key required.

- ## ETL Steps
1. **Extract:** Load the English Premier League match CSV directly from GitHub into a `pandas` DataFrame and filter out unplayed fixtures without full-time scores (`ft_home`, `ft_away`).
2. **Transform:**
   - Compute match-level metrics (`total_goals`, `home_goal_diff`).
   - Aggregate home and away team statistics (`matches_played`, `goals_for`, `goals_against`, `goal_diff`, `total_shots`, and `goals_per_match`), then sort by goal difference and goals scored.
3. **Load:** Export the cleaned team summary table to `data/processed/output.csv`.

## How to Run
### Option 1: Google Colab
1. Open the `.ipynb` notebook in Google Colab.
2. Run all cells (`Runtime` -> `Run all`).
3. Inspect or download the generated file from `data/processed/output.csv`.

### Option 2: Local Environment
1. Install dependencies:
   ```bash
   pip install -r requirements.txt


## Output (`data/processed/output.csv`)
Each row represents a club with aggregated match totals from completed fixtures:
- `team`: Club name
- `matches_played`: Total completed league matches played
- `goals_for`: Total full-time goals scored (`ft_home` + `ft_away`)
- `goals_against`: Total full-time goals conceded
- `goal_diff`: Goal difference (`goals_for - goals_against`)
- `total_shots`: Combined home and away shots recorded
- `goals_per_match`: Average goals scored per match (rounded to 2 decimal places)

### Example Output
| team | matches_played | goals_for | goals_against | goal_diff | total_shots | goals_per_match |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Brighton | 12 | 26 | 10 | 16 | 210 | 2.17 |
| Brentford | 12 | 24 | 11 | 13 | 164 | 2.00 |
| Arsenal | 12 | 19 | 9 | 10 | 164 | 1.58 |
| Man City | 12 | 24 | 16 | 8 | 180 | 2.00 |
| Liverpool | 12 | 19 | 11 | 8 | 209 | 1.58 |
