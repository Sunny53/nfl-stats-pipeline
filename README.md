# NFL Stats Pipeline

[![CI](https://github.com/Sunny53/nfl-stats-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Sunny53/nfl-stats-pipeline/actions/workflows/ci.yml)

An end-to-end analytics project on NFL quarterback and wide receiver performance. A Python ETL pipeline pulls weekly player stats and offensive snap counts, joins them across datasets, computes custom efficiency and consistency metrics, and loads a star-schema PostgreSQL database. Two front ends: an interactive **Power BI report** for analysis and a **Streamlit app** with 12 leaderboard views.

[**Power BI report**](https://app.powerbi.com/view?r=eyJrIjoiNzhiZDEyNmItNmViNy00MmZiLWE2MzUtMDljNTg5ZDgzOTUzIiwidCI6IjQ3YjVmODA0LWRjNGQtNGFjYi05NTQ2LTgyMjM3ZTJkNGViOCIsImMiOjZ9) | [**PDF of the report**](docs/NFL_dashboard.pdf) | [**Streamlit app**](https://nfl-stats-pipeline.streamlit.app/) (free hosting: if the app has been idle, click the wake-up button and give it about 30 seconds) 

**Current data:** 440 players, 1,469 qualified player-seasons, 11 seasons (2015-2025).

## What this answers

Which quarterbacks and receivers are both **efficient** (yards per offensive snap) and **steady** (low week-to-week variability), and how has that changed over time?

### Key findings

* **QB efficiency has drifted down since its peak.** League-wide QB yards per snap peaked around 2018 at about 3.96 and was 3.62 in 2025.
* **Efficiency and consistency are moderately related, more so for receivers.** Across qualified player-seasons the correlation is r = 0.34 for QBs and r = 0.50 for WRs (partly by construction, since both metrics come from the same weekly yards). In 2025, six QBs are above the average of qualified QBs (800+ snaps) on both measures: Matthew Stafford, Dak Prescott, Sam Darnold, Patrick Mahomes, Jared Goff, and Drake Maye. Among WRs with 800+ snaps, seven clear the average on both: George Pickens, Zay Flowers, Amon-Ra St. Brown, Ja'Marr Chase, Alec Pierce, Chris Olave, and Jaxon Smith-Njigba, who sits well apart from the rest.
* **Pooled career rankings reward small samples unless a minimum is set.** With a low snap minimum over 11 seasons, a quarterback with roughly 1,000 snaps can land in a career top 10, so the report exposes the minimum as a slicer.

## Architecture

```mermaid
flowchart LR
    A[nflreadpy<br/>weekly stats] --> E[extract.py]
    B[nflreadpy<br/>snap counts] --> E
    C[nflreadpy<br/>ID crosswalk] --> E
    E -->|joined weekly rows| T[transform.py<br/>seasonal aggregates + metrics]
    T --> L[load.py<br/>SQLAlchemy]
    L --> D[(Supabase PostgreSQL<br/>dim_players, fact_player_seasons)]
    D --> V[12 SQL leaderboard views]
    V --> S[Streamlit dashboard]
    D -->|read-only role| P[Power BI report<br/>DAX measures]
```

## Two front ends

||Power BI report|Streamlit app|
|-|-|-|
|Purpose|Exploratory analysis and storytelling|Fast leaderboards and player search|
|Logic lives in|DAX measures over the base tables|12 SQL views|
|Multi-season efficiency|Total yards / total snaps (weighted)|Unweighted average of season values|
|Pages / views|Overview, Leaderboards, Efficiency vs Consistency, Player Profile, Methodology|QB / WR leaderboards, player search, methodology|

Because the two calculate multi-season values differently, career numbers can differ slightly between them. The Power BI definition is the weighted one.

### Power BI report

* **Model:** a star schema with `dim_players`, `dim_season` and `fact_player_seasons`, connected to Supabase through a read-only Postgres role.
* **DAX techniques:** ratio measures built from base totals, `RANKX` with `ALLSELECTED`, what-if parameters (minimum snaps, Top N), a field parameter metric switcher, prior-year comparison, dynamic titles, conditional team colors, and drill-through to a player profile.
* **Pages:** Overview (league trend and KPIs), Leaderboards, Efficiency vs Consistency (scatter), Player Profile (drill-through, compared with the position average), and a Methodology page.
* **Source:** the report project is in [`powerbi/`](powerbi/) as a Power BI Project (`.pbix`), so the model and measures are readable in the repo. The DAX is also in [`powerbi/nfl_measures.dax`](powerbi/nfl_measures.dax).

## Screenshots

### Power BI

![Methodology page:](docs/images/powerbi-methodology.png)

![Overview page: league trend and KPIs](docs/images/powerbi-overview.png)

![Leaderboards page](docs/images/powerbi-leaderboards.png)

![Efficiency vs Consistency](docs/images/powerbi-scatterplot.png)

![Player Profile page: a player against the position average](docs/images/powerbi-profile.png)

### Streamlit

![NFL dashboard demo cycling through QB leaderboard, WR leaderboard, and player search](docs/images/dashboard-demo.gif)

![QB leaderboard showing Snap Efficiency career split rankings](docs/images/qb-leaderboard.png)

![WR leaderboard showing Consistency Score 1-year split rankings](docs/images/wr-leaderboard.png)

![Player Search results for Aaron Rodgers with career stats](docs/images/player-search.png)

![Methodology page explaining Snap Efficiency, Consistency Score, thresholds, and data sources](docs/images/methodology.png)

## Tech stack

Python, pandas, SQLAlchemy, PostgreSQL (Supabase), Power BI (DAX), Streamlit, pytest, GitHub Actions.

Extraction uses `nflreadpy` for weekly stats, snap counts, and the player-ID crosswalk. Its Polars DataFrames are converted to pandas for the existing transform pipeline. This requires Python 3.10 or newer.

## Data model

```mermaid
erDiagram
    dim_players ||--o{ fact_player_seasons : "player_id"
    dim_players {
        text player_id PK
        text name
        text position
    }
    fact_player_seasons {
        text player_id FK
        int season_year
        text team
        int games
        int snaps
        int attempts
        int yards
        numeric snap_efficiency
        numeric weekly_cv
        numeric consistency_score
    }
```

Schema definitions live in `database/schema.sql` and the leaderboard views in `database/views.sql`, kept separate from the Python code so they are version-controlled and repeatable. The diagram shows the main columns only.

## Metrics

**Snap Efficiency**: yards produced per offensive snap.

* QB: `passing_yards / offensive_snaps`
* WR: `receiving_yards / offensive_snaps`

**Consistency Score**: how steady a player is week to week, based on the Coefficient of Variation (CV) of weekly yards, computed from game-level data *before* it is aggregated to seasons.

```
CV = std\_dev(weekly\_yards) / mean(weekly\_yards)
consistency\_score = max(0, 100 - (CV x 100))
```

|Score|Reading|
|-|-|
|70+|very consistent producer|
|40-60|boom/bust|
|0|extremely volatile|

Edge cases: a single-game season gets a neutral 50 (CV is undefined), and a season with zero production scores 0.

**Qualifying thresholds** (only qualified players appear in leaderboards): QB 200+ pass attempts, WR 40+ targets.

## Engineering decisions

* **Real snap counts instead of estimates.** An earlier version estimated snaps from games played. It now uses actual offensive snap counts, and players with no snap data are dropped (inner join) rather than approximated, trading coverage for accuracy.
* **Three-dataset join.** Snap counts use PFR player IDs and weekly stats use GSIS IDs, so a third ID crosswalk dataset maps one to the other before joining on player, season, and week.
* **Regular season only.** The regular-season filter is applied to the weekly and snap datasets independently so playoff games don't inflate seasonal totals.
* **Dynamic season range.** The season range is computed from the current date, so new seasons are picked up without code changes.
* **Latest player identity.** Player names come from nflreadpy's `player_display_name`, and the player dimension keeps each player's latest name and position.
* **Edge cases handled explicitly.** Missing IDs, null snap counts, zero production, and single-game seasons each have defined behavior and unit tests.
* **Secure database access.** User-driven queries are parameterized, dynamic view names are checked against whitelists (`VALID_POSITIONS`, `VALID_METRICS`, `VALID_SPLITS`), secrets live in Streamlit's secrets manager or a gitignored `.env`, and nothing is hardcoded in source. The Power BI report connects with a separate read-only role.
* **Metrics in the BI layer.** The Power BI report stores raw components and calculates ratios in DAX, so a weighted multi-season value and any filter combination come from one measure instead of one SQL view per case.

## Data quality

Extraction logs the number of snap-count rows without a PFR-to-GSIS crosswalk and weekly QB/WR rows without a snap-count match. Unmatched weekly rows remain excluded, and extraction raises an error if no rows remain.

## Leaderboard views

12 views, one per combination of position (QB, WR), metric (snap efficiency, consistency), and time split (1 year, 5 year, career), for example `vw_leaderboard_qb_consistency_5yr`. In these views, career values are the unweighted average of a player's qualified seasons.

## Known limitations

* **One team per player-season.** The fact table stores a single team and the pipeline takes the first team of the season, so traded players can show only one team. Planned fix: a weekly fact table that stores the team on every game.
* **Multi-season consistency is approximate.** It is the games-weighted average of season scores, not recomputed from weekly data.
* **WR `attempts` is not targets.** Targets and receptions are not stored in the fact table, so WR yards per target can't be reproduced from it.
* **Context is not adjusted.** Snap-based metrics do not account for opponent, scheme, or game situation, and consistency is not adjusted for injuries.
* **Coverage.** Data runs 2015-2025 via `nflreadpy`. Coverage for 2015-2018 improved because of the new snap-count source (observed, not proven as the only cause). Players without matching snap-count data are excluded, which slightly reduces coverage for early seasons. `nflreadpy` is currently marked experimental, so upstream API or data-schema changes may require follow-up adjustments.
* **Full refresh.** The load step truncates and reloads rather than upserting.

## Run locally

```bash
git clone https://github.com/Sunny53/nfl-stats-pipeline.git
cd nfl-stats-pipeline
# Use Python 3.11 (matches .python-version and CI).
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
```

`requirements.txt` contains only the Streamlit app/dashboard dependencies and is
the file Streamlit Community Cloud installs. See the [Community Cloud app
dependencies documentation](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/app-dependencies).
To run the ETL pipeline locally, install its additional dependencies with
`requirements-etl.txt` (it includes `-r requirements.txt`):

```bash
pip install -r requirements-etl.txt
```

For Streamlit Community Cloud, select Python 3.11 in the [Advanced settings
Python version dropdown](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy#optional-configure-secrets-and-python-version)
when deploying.

Create a `.env` file in the project root:

```
SUPABASE\_DB\_URL=your\_supabase\_connection\_string
```

Then run the pipeline and the app:

```bash
python -m etl.pipeline
python -m streamlit run streamlit\_app/app.py
```

### Open the Power BI project

Open `powerbi/` in Power BI Desktop (Windows) using the `.pbix` file. Data is imported from Postgres, so you will need to point the connection at your own database and credentials (a read-only role is recommended; passwords are not stored in the repo).

## Tests

```bash
pip install pytest
python -m pytest -v
```

The tests cover the consistency score (including edge cases), seasonal aggregation, efficiency metrics, qualifying thresholds, and the full transform output schema. They run offline on small hand-built DataFrames, and CI runs them on every push.

## Project structure

```
nfl-stats-pipeline/
├── etl/
│   ├── extract.py        # Downloads and joins NFL data
│   ├── transform.py      # Weekly -> seasonal, metrics, thresholds
│   ├── load.py           # Writes to Supabase
│   ├── pipeline.py       # Orchestrates ETL
│   └── deploy\_views.py   # Deploys the SQL views
├── database/
│   ├── schema.sql        # Table definitions
│   └── views.sql         # Leaderboard views
├── powerbi/              # Power BI project (.pbix) and DAX measures
├── streamlit\_app/        # Streamlit app
├── docs/                 # Screenshots and PDF export of the report
├── tests/                # Unit tests
└── .github/workflows/    # CI
```

## Roadmap

* \[x] Real snap counts, regular-season filtering, dynamic seasons
* \[x] Real consistency score from weekly data
* \[x] 12 SQL leaderboard views
* \[x] Unit tests and CI
* \[x] Migrate extraction from `nfl_data_py` to `nflreadpy`; include the latest completed season
* \[x] Power BI report with DAX measures, drill-through, and a methodology page
* \[ ] Weekly fact table (`fact_player_weeks`) with the team on every game, to fix split-team seasons and recompute multi-season consistency from weekly data
* \[ ] Current-season time split: add an in-progress "Current season" option alongside 1 year, 5 year, and Career in the leaderboards. It would pull the live season from nflreadpy (player stats refresh nightly after game days), use thresholds scaled to games played so far, label results as in progress, and keep the season out of the 5-year and Career views until it finishes.
* \[ ] Scheduled in-season refresh: run the pipeline weekly during the season with a GitHub Actions workflow, using the database connection string stored as a repository secret.
* \[ ] Clutch Performance Index
* \[ ] Value Per Dollar (production relative to salary via OverTheCap)
* \[ ] Fatigue Factor (short rest, travel distance, weather)
* \[ ] Momentum Shifts (big play analysis)

## Data source

NFL data comes from the [nflverse](https://github.com/nflverse) project through `nflreadpy`.

Built by [Sunny Patel](https://github.com/Sunny53).
