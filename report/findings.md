# PitchPulse: Findings

## Objective
Analyse 17 Premier League seasons (2009/10 to 2025/26) to find what influences
match results, and build an interactive Tableau dashboard to present the findings.

## Case study question
What wins Premier League matches: home advantage, shot efficiency or team form?

## Data and method
- Source: football-data.co.uk, one file per season
- Coverage: 17 seasons, 6,460 matches (380 per season), 42 clubs
- Cleaning: merged seasons, fixed date formats, checked for missing values,
  duplicates and inconsistent team names (none found), corrected data types,
  renamed columns
- Derived fields: result label, total goals, points, goal difference,
  form (points from the previous 5 matches within the same season)
- Tools: Python (pandas, matplotlib, seaborn) for preparation and EDA; Tableau for the dashboard

## Findings

### Q1. How big is home advantage, and has it changed?
- Home teams won 45.1% of matches, draws were 24.3% and away wins 30.6%.
- Home wins were the most common result in 16 of 17 seasons.
- 2020/21, largely played without spectators, was the exception: 37.9% home wins
  versus 40.3% away wins. Home and away goals were almost equal that season (1.35 vs 1.34).
- The home goal advantage was larger early on (1.70 vs 1.07 in 2009/10).
- Caution: each season has only 380 matches, so small swings are within chance.
  The data cannot prove that empty stadiums caused the 2020/21 drop.

### Q2. Do more shots lead to wins?
- Winning teams averaged 6.34 shots on target versus 3.85 for losing teams
  (14.48 vs 11.01 total shots).
- Correlation with goal difference: shots on target 0.43, shots 0.34, corners 0.13.
- Fouls and cards show almost no link to results.
- Caution: shots on target partly lead to goals by definition, and the strongest
  link is still only moderate.

### Q3. How have goals changed over time?
- Goals per match stayed between about 2.6 and 2.85 for most seasons, averaging about 2.8.
- 2023/24 was an outlier at 3.28, with both home (1.80) and away (1.48) goals at record highs.
- Scoring returned to about 2.75 by 2025/26.
- Caution: the data cannot explain why 2023/24 was high-scoring.

### Q4. Which teams are dominant or consistent?
- Man City were the most dominant (82.4 points per season on average),
  ahead of Liverpool (73.0) and Arsenal (72.8).
- Arsenal were the most consistent of the top clubs (standard deviation 8.5),
  Liverpool the least (14.5).
- Everton were steady (9.0) but about 20 points per season below Arsenal,
  so consistency and strength are separate things.
- Caution: teams that were relegated have fewer seasons (Leicester 10, Aston Villa 14),
  and variation partly reflects long-term rises and falls.

### Q5. Does recent form relate to the next result?
- Win rate rose from 28.3% (0-3 points from last 5) to 34.0%, 43.4% and 53.6% (12-15 points).
- Loss rate fell from 47.2% to 24.3%. Draws stayed near 24% in every band.
- Band sizes: 1,827, 4,833, 3,362 and 1,198 matches.
- Caution: form partly reflects team quality, so this is an association, not proof
  that momentum causes wins.

### CONCLUSION 
Overall, the analysis suggests that home advantage, attacking performance (particularly shots on target), and recent form all play an        important role in influencing match results. However, none of these factors alone can determine the outcome of a match. Instead, results appear to reflect a combination of these factors, with the overall quality of a team influencing how effectively they translate them into  performance.

## Limitations
- No possession, xG or player data, so "dominance" is measured only through shots and corners
- Shot counts do not capture shot quality
- Descriptive analysis only: patterns are associations, not proven causes
- Form is calculated within a season, so the first five matches of each team's season have no form value
- Data is a fixed snapshot and does not update automatically

