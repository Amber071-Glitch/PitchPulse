# PitchPulse: Premier League Match Analytics Dashboard

An interactive Tableau dashboard built on 17 seasons of Premier League results (2009/10 to 2025/26). It looks at what actually goes along with winning a match: home advantage, shots on target and recent form. Python (pandas) handles the data collection, cleaning and exploration, and Tableau handles the dashboard.

I made this as my individual project for the Data Visualization course in my B.Tech CSE (Data Science) program at UPES, Dehradun.

**Live dashboard:** [add your Tableau Public link here]

![Overview page](dashboard/screenshots/overview.png)

## Contents

- [Why I picked this project](#why-i-picked-this-project)
- [The question](#the-question)
- [What I found](#what-i-found)
- [The dashboard](#the-dashboard)
- [Data](#data)
- [How the pipeline works](#how-the-pipeline-works)
- [Run it yourself](#run-it-yourself)
- [Repository structure](#repository-structure)
- [Things that went wrong](#things-that-went-wrong)
- [Limitations](#limitations)
- [Next steps](#next-steps)
- [Credits](#credits)
- [About me](#about-me)

## Why I picked this project

The course asked for a dashboard and a case study on the same topic. I looked at a few ideas first (IPL, road accidents in India, EV adoption) and ended up with the Premier League for practical reasons. The data is free and clean, there are enough seasons to see trends, and the questions behind it are ones anyone can follow without a lecture: does playing at home help, do the teams that shoot more win more, does a good run of form carry over?

One thing worth saying early: this is a **descriptive** project. It summarises and visualises what happened in past matches. There is no prediction model in here, and I have tried to word every finding as "linked to" rather than "causes".

## The question

> What wins Premier League matches: home advantage, shot output or team form?

I split that into five smaller questions, and each one has a place in the dashboard:

1. How big is home advantage, and has it changed over the seasons (including 2020/21, which was mostly played without fans)?
2. Do more shots and shots on target lead to wins, and how strong is the link?
3. How have goals per match changed over time?
4. Which teams are the most dominant, and which are the most consistent?
5. Does a team's recent form relate to its next result?

## What I found

All numbers below come from the notebooks in this repo and match what the dashboard shows when no filters are applied.

- **Home advantage is real but not huge.** Home teams won 45.1% of the 6,460 matches, 24.3% were draws and 30.6% were away wins. Home wins were the most common result in 16 of the 17 seasons.
- **2020/21 is the odd one out.** It is the only season where away wins (40.3%) beat home wins (37.9%), and home and away teams scored almost the same number of goals (1.35 vs 1.34). That lines up with matches being played without crowds, but one season can't prove the cause.
- **Shots on target separate winners from losers best.** Winning teams averaged about 6.3 shots on target against 3.9 for losing teams. Correlation with goal difference is 0.43 for shots on target, 0.34 for total shots and 0.13 for corners. Fouls and cards show almost no link.
- **Goals per match are steady at about 2.8**, with one big exception: 2023/24 reached 3.28, with both home and away scoring at record levels.
- **Man City are the most dominant team** (82.4 points per season on average). Arsenal were the steadiest of the top clubs (standard deviation 8.5 points) and Liverpool the most up and down of the top six (14.5).
- **Recent form matters, with a catch.** The win rate climbs from 28.3% for teams with 0 to 3 points from their last five matches to 53.6% for teams with 12 to 15 points. Some of that is just good teams being good, so I treat it as an association and not as proof that momentum wins games.

## The dashboard

The workbook has three pages, all using one colour code: green for home wins and wins, grey for draws, red for away wins and losses.

| Page | Answers | What's on it |
|---|---|---|
| Overview | Q1, Q3 | Result split by season, home vs away goals, goals per match, a KPI tile you can switch between four metrics |
| Match Outcome Drivers | Q2, Q5 | Average of a chosen attack statistic by result, goal difference by shots on target, results by recent form |
| Team Analysis | Q4 | Dominance vs consistency scatter, points by season for a chosen team, home vs away form |

![Match Outcome Drivers page](dashboard/screenshots/match-outcome-drivers.png)

![Team Analysis page](dashboard/screenshots/team-analysis.png)

### How to use it

- **Season filter:** pick any set of seasons and the charts and KPI tile on the Overview and Match Outcome Drivers pages follow. On Team Analysis the filter only controls the scatter, because the team trend charts are meant to show all seasons.
- **Select KPI (Overview):** switches the tile between Total Matches, Goals per Match, Home Win % and Away Win %. It is one worksheet driven by a parameter, not four separate ones.
- **Select Attack Stat (Match Outcome Drivers):** switches between shots on target, total shots, corners, fouls and yellow cards.
- **Click to explore:** clicking a season, a result or a form band highlights or filters the other charts on the same page. Clicking a team on the scatter chooses the team for the two charts beside it.
- **Minimum Seasons (Team Analysis):** hides teams with fewer seasons in the data, so a club that spent two years in the league doesn't sit next to Arsenal.

Charts also have tooltips, and buttons move you between pages.

## Data

All match data comes from [football-data.co.uk](https://www.football-data.co.uk), which publishes one CSV per Premier League season.

| Item | Detail |
|---|---|
| Seasons | 2009/10 to 2025/26 (17) |
| Matches | 6,460 (380 per season) |
| Clubs | 42 |
| Kept | Date, teams, full-time and half-time goals, shots, shots on target, corners, fouls, yellow and red cards, result |
| Left out | Betting odds, possession, player-level data |

The raw files have between 62 and 132 columns depending on the season, because betting columns were added over the years. I only kept the 21 columns that exist in every season.

### Processed files (in `data/processed/`)

| File | Rows | One row per | Main columns |
|---|---|---|---|
| `pl_matches_clean.csv` | 6,460 | match | Season, Date, Home Team, Away Team, goals, shots, shots on target, corners, fouls, cards, Result, Total Goals, MatchID |
| `pl_team_matches.csv` | 12,920 | team per match | Team, Opponent, Venue, Goals For and Against, shots, Result (Win/Draw/Loss), Points, Goal Diff, Form Last 5, Form Band |
| `pl_team_seasons.csv` | 340 | team per season | Season, Team, Points, Goals_For, Goals_Against, Goal Diff |

The team-level table exists because Tableau struggles with team charts when each row holds both a home and an away team. Stacking every match twice (once from each side) solves that.

## How the pipeline works

Everything runs in three notebooks, in order.

**1. `01_data_collection.ipynb`** downloads the 17 season files into `data/raw/` and checks that each one has 380 matches. The raw files are never edited, so the whole thing can be rerun from scratch.

**2. `02_data_cleaning.ipynb`** does the cleaning and builds the tables:

- merges the seasons and keeps the 21 common columns
- parses dates (they are day-first) and sorts matches in time order
- checks for missing values, duplicate fixtures, matches per season and inconsistent club names (none found)
- fixes data types and renames the cryptic column codes to readable names
- adds Result and Total Goals, builds the team-level table, and adds Points and Goal Diff
- calculates **Form Last 5**, which is the points a team collected in its previous five matches *within the same season*, then groups it into four bands (0-3, 4-7, 8-11, 12-15)
- builds the team-season table

I checked the team table against results I know: Man City 98 points and Liverpool 97 in 2018/19, Leicester 81 in 2015/16.

**3. `03_eda.ipynb`** tests each of the five questions before anything is built in Tableau, so the dashboard only contains patterns that actually held up.

Then the three processed CSVs are loaded into Tableau and the dashboard is built on top of them.

## Run it yourself

You need Python 3 (I used 3.14, with pandas 3.x) and an internet connection for the first notebook.

```bash
git clone https://github.com/YOUR-USERNAME/PitchPulse.git
cd PitchPulse
python -m venv .venv
.venv\Scripts\activate          # Windows (PowerShell)
# source .venv/bin/activate     # Mac / Linux
pip install -r requirements.txt
```

Open the notebooks in VS Code (or Jupyter) and run them in order, 01 to 03. The notebooks use relative paths such as `../data/raw`, so they expect to be run from inside the `notebooks/` folder.

To see the dashboard, open `dashboard/PitchPulse.twbx` in Tableau Public. It is a packaged workbook, so the data is bundled and there is nothing to relink. If you rerun the notebooks and want fresh data in Tableau, refresh the data source.

## Repository structure

```
PitchPulse/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                  season CSVs exactly as downloaded
│   └── processed/            cleaned match, team-match and team-season tables
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_eda.ipynb
├── dashboard/
│   ├── PitchPulse.twbx       Tableau workbook (data included)
│   └── screenshots/
├── report/
│   ├── scope.md              what the project set out to do
│   ├── findings.md           working notes and results
│   └── case_study.pdf        final case study report
└── docs/
```

## Things that went wrong

Mostly small things, but they cost me time, so here they are in case they save someone else's.

- **Whole numbers came in as decimals.** The downloaded CSVs end with blank rows, which made pandas read goals and shots as floats. I dropped the blank rows first and then converted the columns back to integers.
- **Form across seasons was misleading.** My first idea for "last 5 matches" would have pulled in results from the previous season, sometimes from a different squad or a different division. I reset it every season instead. The price is that the first five matches of each team's season have no form value, so the form analysis uses 11,220 of the 12,920 team-match rows.
- **Tableau drew my KPI label twice.** It started as soon as I added the second and third tables, because the label field was built from a parameter only and didn't belong to any table. Wrapping it in an aggregate fixed it.
- **Tableau Public saves online by default.** I only found out after a confusing error that I had to use Save As to keep the `.twbx` on my own computer.

## Limitations

- No possession or expected goals (xG) data, so "dominance" is only measured through shots, shots on target and corners.
- Shot counts say nothing about shot quality.
- Everything is descriptive. These are associations, not proven causes.
- A season is only 380 matches, so a swing of a couple of percentage points between seasons can easily be chance.
- Teams that were relegated have fewer seasons in the data, so their averages are less comparable.
- The dashboard is a fixed snapshot. It does not update itself when a new season is played.
- Some charts use a zoomed axis (goals per match, for example) so the pattern is visible. That makes differences look bigger than they are, which is why those charts have a reference line at the average.

## Next steps

- Add possession and xG data to measure dominance and shot quality properly.
- Build a simple model (logistic regression for the match result) and test it on seasons it hasn't seen. That would turn this from descriptive into predictive.
- Refresh the data automatically so the dashboard stays current.
- Bring in player-level data to see which individuals drive team results.

## Credits

- Match data: [football-data.co.uk](https://www.football-data.co.uk). Please credit them if you reuse the data.
- Dashboard built with [Tableau Public](https://public.tableau.com).
- Analysis in Python with pandas, matplotlib and seaborn.

The code and notebooks are shared for learning purposes. [Add a licence here if you want one, for example MIT.]

## About me

[Your name], B.Tech CSE (Data Science), UPES, Dehradun.

GitHub: [your profile link] | LinkedIn: [your link] | Email: [your email]

If you spot a mistake in the numbers or have an idea for the dashboard, open an issue or send me a message.