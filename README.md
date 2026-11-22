# NFL Roster Lab

### Player Value Analysis and Budget-Constrained Recommendations

NFL Roster Lab combines NFL play-by-play data, salary-cap information, and machine learning to evaluate offensive player value. The project estimates Wins Above Replacement (WAR), compares production with positional peers and cost, and provides an interactive dashboard for exploring potential alternatives.

**Research question:** Can a team-level model determine whether the current starter at a position is worth keeping relative to positional peers and their cost?

**[Open the live dashboard](https://nfl-roster-lab-parsa.truepatio4.chatgpt.site)** · **[View the analysis notebook](Studio2_code.ipynb)**

Developed as a UNC Charlotte data science team project. The analysis covers **2015–2024**; the latest exported player results describe the **2024 season**.

## What the Project Does

- Cleans and combines play-by-play, schedule, and historical contract data.
- Assigns offensive Expected Points Added (EPA) credit to QBs, RBs, WRs, and TEs.
- Uses a team-level regression to translate EPA above replacement into estimated WAR.
- Compares WAR with expected production at a player's salary-cap share.
- Trains logistic regression and decision tree classifiers to score positive surplus value in the following season.
- Recommends same-position players within a selected cost limit.
- Displays results through a browser-based player explorer, comparison tool, and recommender.

## Quick Start: Open the Dashboard Locally

The website runs from the exported results. Running the Python analysis is only necessary when refreshing or changing the model output.

```bash
git clone https://github.com/TEAM-CVS/Project_DTSC2.git
cd Project_DTSC2
python3 -m http.server 8000 --directory "nfl-roster-UI 2"
```

Open **http://localhost:8000** in a browser. Keep the terminal running while using the dashboard; press **Ctrl+C** to stop the server.

The folder name includes a space and the number `2`, so keep the quotation marks in the command. If your environment uses `python` instead of `python3`, substitute that command.

The UI uses HTML, CSS, and JavaScript, with no JavaScript package installation or build step. Serve it through HTTP because it loads `data.json` with `fetch()`.

## Data and Scope

The notebook loads data through [nflreadpy](https://nflreadpy.nflverse.com/):

| Source | Use in this project |
| --- | --- |
| nflverse play-by-play | EPA, player involvement, play counts, and game context |
| nflverse schedules | Regular-season team wins, with ties counted as half a win |
| Historical contract data from OverTheCap, accessed through nflreadpy | Player identifiers, positions, draft information, cap hits, and cap shares |

The committed export contains **206 qualified player-seasons**, all from 2024, with a recorded cap hit for every row.

| Position | Minimum credited plays | Qualified players in the export |
| --- | ---: | ---: |
| QB | 200 | 41 |
| RB | 100 | 53 |
| WR | 60 | 77 |
| TE | 40 | 35 |
| **Total** | | **206** |

These counts cover the qualified player pool, including eligible backups. Positions follow the notebook's contract-position mapping. Team labels describe the player's main team during the historical season.

## Methodology

### 1. Clean and combine the data

The analysis retains regular-season pass/run plays with valid EPA and an offensive team. It excludes deleted plays, kneels, spikes, and two-point attempts, and standardizes historical team abbreviations.

Contract season histories are expanded into player-season records. Repeated player-season-team entries are collapsed using the maximum reported cap value within each group, then values are summed across teams for players who moved during a season. Performance and salary records are joined using GSIS player IDs and season.

### 2. Attribute offensive EPA

- On targeted pass plays, the QB receives **50%** of EPA and the target receives the remaining **50%**.
- The QB receives full EPA credit for dropbacks without a qualifying target, including sacks and scrambles.
- Designed-run EPA is credited to the rusher; scrambles are already included in the QB calculation.

This is an explicit attribution assumption rather than a complete separation of individual skill from team context.

### 3. Estimate replacement level and WAR

Players are ranked by credited play volume within each team-season and position. The replacement calculation treats the top **1 QB, 1 RB, 3 WRs, and 1 TE** as starters. Pooled non-starter EPA per play defines replacement level for each position.

```text
EPA above replacement = credited EPA − (replacement EPA per play × credited plays)
WAR = EPA above replacement × estimated wins per EPA
```

The default pooled team regression estimates approximately **0.02634 wins per EPA**, or about **38 EPA per win**, with an explanatory R² of approximately **0.75**. This R² describes the team-wins regression, not the player classifier.

### 4. Compare production with cost

Separate position-level price curves estimate expected WAR at a given cap share:

```text
Expected WAR = position intercept + (position slope × cap share)
Surplus WAR = actual WAR − expected WAR
```

The notebook also reports within-position, within-season surplus ranks and standardized scores. The initial `overpaid`, `fair`, and `keep (bargain)` labels are descriptive model categories.

### 5. Predict next-season surplus value

The classification target is **positive surplus WAR in the following season**. The refined feature set combines:

- Shrunk EPA-above-replacement rates from the current season and up to three seasons of history.
- Historical credited-play volume and current WAR.
- Current-season cap share and position indicators.
- Experience, draft round, undrafted status, and a rookie-deal proxy.

The rookie-deal flag represents a player's first four seasons; it is not a direct check of contract terms. The refined comparison removes the earlier `surplus_war` input and uses balanced class weights. Logistic regression inputs are standardized using training data.

## Model Evaluation and Results

The time-based split uses **922 training examples** with feature seasons through 2021 and **284 held-out examples** with later feature seasons. The price curve used for the refined target is fitted on outcome seasons through 2022.

| Feature set | Model | Test accuracy | ROC AUC |
| --- | --- | ---: | ---: |
| Original, one season | Logistic regression | 58.1% | 0.591 |
| Original, one season | Decision tree | 58.1% | 0.572 |
| Smoothed history + rookie features | **Logistic regression** | **59.5%** | **0.625** |
| Smoothed history + rookie features | Decision tree | 58.8% | 0.569 |

The majority-class accuracy baseline is **52.1%**. AUC of **0.5** represents chance ranking.

Using 1,000 test-set bootstrap resamples:

- Refined logistic AUC: **0.625**, with a 95% interval of **0.564–0.690**.
- AUC gain over the original logistic model: **+0.034**, with a 95% interval of **−0.016 to +0.081**.

The refined logistic model has the highest reported AUC, but the gain interval includes zero. Its improvement over the original is uncertain, and its predictive signal is modest. These values reflect the notebook's saved numeric outputs; some explanatory notebook text still quotes an earlier run.

The final scoring step refits the refined logistic model on all labeled examples and scores qualified players in the latest available season.

## Recommender and Dashboard

| Mode | Behavior |
| --- | --- |
| **Rank a position** | Filters qualified players at one position by budget, then ranks them by next-season value score. |
| **Compare alternatives** | Excludes the selected player and compares same-position peers. “Higher scores only” requires a strictly higher model score. |
| **Rank by WAR** | Ranks same-position alternatives by WAR within the budget. Alternatives can have lower WAR than the selected player. |

Budgets can use **cap share (%)**, **recorded cap hit in $ millions**, or **no limit**. Limits are inclusive and apply to alternatives, so the comparison player's own cost can exceed the budget. Missing dollar costs are excluded from dollar-budget searches.

The UI also supports player/team/position filters, a production-versus-cost chart, player profiles, comparisons of up to three players, CSV imports, and exports of filtered players or shortlists. The recommender always uses the latest season in the loaded dataset.

The notebook's position recommender can be called directly after defining `recommend_players`:

```python
# Top five QB value scores among players using at most 5% of the cap
recommend_players("QB", n=5, max_cap_pct=5.0)
```

**Interpretation:** `p_keep` is a model output for positive surplus value next season. It does not predict an actual team's retention decision. Calibration has not been evaluated, so the UI presents it as a **value score**, rather than a verified probability. Score changes in the UI are percentage-point differences.

## Run the Python Analysis

Use a Python environment with Jupyter support. One setup option on macOS/Linux is:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas numpy matplotlib nflreadpy scikit-learn statsmodels pyarrow jupyterlab ipykernel
```

Open `Studio2_code.ipynb` in VS Code with Jupyter support, select this environment as the kernel, and execute the cells in order through **Score the current players**. Data-loading cells require internet access and download multiple seasons of play-by-play data.

Run the recommender cells when you want their interactive prompts and plots. Enter names as they appear in the scored data; the notebook matches names without regard to capitalization.

Dependency versions and upstream data are not pinned in the current repository. Results may change when packages or source data change.

## Refresh the Website Data

After the model's scoring cell has completed, run this in a new **notebook code cell** from the project folder:

```python
%run -i "./nfl-roster-UI 2/export_for_ui.py"

from pathlib import Path

ui_folder = Path("nfl-roster-UI 2")
(ui_folder / "data.json").write_text(
    ui_results.to_json(orient="records", double_precision=10),
    encoding="utf-8"
)

print(f"Updated website data: {len(ui_results)} qualified players.")
```

The `-i` flag lets the exporter use the notebook's existing model and DataFrames. Use this portable example in place of the notebook's machine-specific export path. If your working directory differs, copy the exporter's absolute path from VS Code and adjust the UI folder path accordingly.

The exporter writes `roster_results.csv`; the remaining code updates the website's default `data.json`. Refresh the local dashboard and commit the refreshed data files to share the results with teammates.

Alternatively, choose **Import results** in the dashboard and select the CSV. Imports stay in browser memory for that session; reloading restores `data.json`. A local or GitHub data update is separate from updating the hosted dashboard deployment.

## Exported Data Fields

| Field | Meaning |
| --- | --- |
| `player`, `gsis_id` | Player name and identifier |
| `position`, `posteam`, `season` | Position, historical main team, and feature season |
| `plays` | Number of credited plays |
| `war` | Estimated wins above replacement |
| `rate_win` | Shrunk EPA above replacement per play over up to three seasons |
| `cap_pct` | Cap share in percentage points: `2.6` means 2.6% |
| `cap_number` | Recorded cap hit in $ millions: `10` means $10 million |
| `rookie_deal` | First-four-seasons proxy, encoded as 0 or 1 |
| `p_keep` | Model score for positive surplus value next season, between 0 and 1 |

The UI requires `player`, `position`, `posteam`, `season`, `cap_pct`, `rookie_deal`, `war`, `rate_win`, and `p_keep`. Include `cap_number` for dollar budgets; `gsis_id` and `plays` are also supported. The current export includes all of these fields.

## Repository Files

| File or folder | Purpose |
| --- | --- |
| `Studio2_code.ipynb` | Data preparation, EDA, WAR calculation, model evaluation, scoring, and notebook recommenders |
| `roster_results.csv` | Exported results for all 206 qualified 2024 players |
| `nfl-roster-UI 2/index.html` | Dashboard layout and page content |
| `nfl-roster-UI 2/styles.css` | Dashboard styling and responsive layout |
| `nfl-roster-UI 2/app.js` | Player explorer, profiles, comparisons, and import/export interactions |
| `nfl-roster-UI 2/engine.js` | Data validation, CSV parsing, and recommendation rules |
| `nfl-roster-UI 2/recommender.js` | Recommendation controls, result charts, and shortlist exports |
| `nfl-roster-UI 2/data.json` | Default dataset loaded by the website |
| `nfl-roster-UI 2/export_for_ui.py` | Bridge from the fitted notebook model to dashboard data |
| `nfl-roster-UI 2/README.md` | Additional UI documentation |

## Limitations and Future Work

- **Coverage:** The model focuses on qualified QBs, RBs, WRs, and TEs. It does not evaluate every roster position or every player.
- **Individual attribution:** EPA shares and replacement levels are modeling assumptions. Coaching, offensive line quality, teammates, and scheme still affect the results.
- **Historical cost:** Current-season cap hits do not represent future contract demands, acquisition costs, dead money, release savings, or player availability. Changing a UI budget filters candidates without recalculating scores.
- **Missing context:** Injury forecasts, suspensions, guarantees, and roster fit are not explicit features in the current implementation.
- **Validation:** Replacement baselines, wins-per-EPA coefficients, and shrinkage priors use pooled data. Fitting every preprocessing step within each training window would strengthen forecast evaluation.
- **Uncertainty:** The test set is limited, calibration is unevaluated, and the AUC improvement is uncertain. Recommendations support further review rather than definitive personnel decisions.

Future work includes rolling time-based validation, calibration checks, projected contract costs, richer availability features, and sensitivity analysis for EPA attribution and replacement-level assumptions.

## Data Attribution

This project uses nflverse data through nflreadpy, with historical contract information originating from OverTheCap. See the upstream documentation for data dictionaries and applicable attribution or reuse terms:

- [nflreadpy documentation](https://nflreadpy.nflverse.com/)
- [nflreadpy data-loading reference](https://nflreadpy.nflverse.com/api/load_functions/)
- [nflverse data repository](https://github.com/nflverse/nflverse-data)

The WAR estimates, surplus-value labels, and recommendation scores in this repository are outputs of this student project.
