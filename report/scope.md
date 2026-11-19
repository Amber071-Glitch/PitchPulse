# PitchPulse: Scope Definition

## Project title
PitchPulse: Premier League Match Performance and Team Analytics Dashboard

## Case study
Understanding What Wins Premier League Matches: Home Advantage, Shot Efficiency
and Team Form Across Seasons

## Objective
Build an interactive Tableau dashboard that analyses Premier League matches over
multiple seasons to find which factors influence match results, and how team
performance and home advantage have changed over time.

## Sub-questions
1. How big is home advantage, and has it changed across seasons (including the
   2020/21 season played largely without spectators)?
2. Do more shots and shots on target lead to wins, and how strong is the link?
3. How have goals per game, cards and fouls changed over time?
4. Which teams are the most dominant or consistent across seasons?
   - Dominant = high average points per season
   - Consistent = low variation (standard deviation) in points per season
5. Does a team's recent form (points from its last 5 matches) relate to its next result?

## Data scope
- Source: football-data.co.uk (Premier League match files)
- Seasons: 2009/10 to 2025/26 (17 seasons, 6,460 matches, 380 per season)
- Variables: goals, half-time score, shots, shots on target, corners, fouls,
  yellow and red cards, match result
- Out of scope: possession, player-level statistics, betting odds, xG

## Tools
- Python (pandas, matplotlib, seaborn) in VS Code for collection, cleaning and EDA
- Tableau for the dashboard

## Deliverables
- Tableau dashboard with 3 pages: Overview, Match Outcome Drivers, Team Analysis
- Case study report with findings, charts and insights
- Cleaned datasets in `data/processed/`
- GitHub repository with notebooks, data, screenshots and README

## Limitations
- No possession or xG data, so dominance is measured only through shots and corners
- Shot counts do not capture shot quality
- Descriptive analysis only: patterns are associations, not proven causes
- Fixed data snapshot, not a live feed