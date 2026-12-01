# Shotcast ⚽

**Live site: https://amir-mirkazemi.github.io/shotcast/** · [Data health](https://amir-mirkazemi.github.io/shotcast/health.html) · [Method](https://amir-mirkazemi.github.io/shotcast/method.html)

[![ci](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/ci.yml/badge.svg)](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/ci.yml) [![data-quality](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/data_quality.yml/badge.svg)](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/data_quality.yml) [![site](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/site.yml/badge.svg)](https://github.com/Amir-Mirkazemi/shotcast/actions/workflows/site.yml)

Shotcast is a soccer data project built end to end. A nightly pipeline collects match data for the big five European leagues, the Champions League, MLS, the AFC Champions League, the Saudi Pro League, the World Cup and the Euros, validates it, and rebuilds a public website that ranks shooters, draws shot maps, forecasts shots on target and publishes a scorecard of how those forecasts turn out.

![Shotcast home](docs/img/site-home.png)

## What is in it

- **A data contract.** Every match file is checked against a Pydantic schema when it is written and again before the site is built. Failures go to a quarantine folder with reasons and never reach a page.
- **A tested warehouse.** Matches load incrementally into DuckDB, and dbt builds and tests the ESPN models nightly (23 of 25 tests pass; the other 2 are warn-only checks on ESPN's own feed). The health page shows the latest run.
- **Models that have to earn their place.** Forecasts use walk-forward testing and a paired bootstrap; a model is used only if it beats the baseline in most test periods and its gain holds up. The site says so when it does not. See the [model card](docs/MODEL_CARD.md).
- **Shot-level xG, tested the same way,** cross-fitted so no shot is scored by a model that saw its match. It feeds player xG, xA, percentile profiles and similar players.
- **A public scorecard.** Forecasts are stored before matches are played and compared with what happened.
- **Monitoring.** Daily checks fail the workflow (GitHub emails the owner) when no competition gets a new match, when a single in-season competition goes silent for more than 25 days, when a file breaks the contract, or when a dbt test fails.

![Forecast page](docs/img/site-forecast.png)

The screenshots are refreshed from the live site by the `screenshots` workflow (Actions tab, run manually).

## Architecture

```mermaid
flowchart LR
    A[ESPN public endpoints<br/>scoreboard, summary, commentary] -->|espn_backfill: resumable,<br/>rate limited, retries| B[(S3: one JSON per match)]
    B -->|schemas.py: Pydantic contract| Q[(quarantine)]
    B --> W[(DuckDB warehouse<br/>incremental load)]
    W --> D[dbt: staging, dims, facts, mart<br/>25 tests]
    B --> F[forecast.py<br/>walk-forward + bootstrap gate]
    B --> X[xg.py<br/>shot xG, cross-fitted]
    B --> S[site.py + Jinja2]
    F --> S
    X --> S
    S --> P[GitHub Pages<br/>static site]
    D --> H[health page + daily alert]
    G[GitHub Actions<br/>nightly] -.runs.-> A
    G -.-> F
    G -.-> S
```

Nightly flow: `espn-backfill` (last five days) → `data-quality` (warehouse load, dbt, health check) → `forecast` → `site`.

## Scale at v1.0.0 (from the live health page, 2026-11-30)

| | |
|---|---|
| Matches stored | 15,739 across 11 competitions |
| Files failing the data contract | 0 |
| dbt | 10 models, 23 of 25 tests passing |
| Shots with a location | about 94% in the major leagues |
| Matches reconciled with ESPN's own shot totals | 97% to 99% in the big five leagues and MLS |

## Known limitations

- **The data is ESPN's unofficial feed.** It can change or disappear. No raw ESPN data is committed or redistributed; see the data notes below.
- **Saudi Pro League has no shot locations.** ESPN publishes only key events for most Saudi matches, so shot maps and xG are missing there. Goals, shots, shots on target and assists come from ESPN's player statistics, and only seasons from 2024-25 on have them. The league page says so. Paid data would be needed to fix it.
- **xG runs high.** In the walk-forward test the model predicts about 20% more goals than happened, in every probability group. The test periods are later than the matches it learned from and have a lower goal rate. Use xG to compare players with each other, not as an exact count of goals. A player's xG is hidden when under half of his shots have a location.
- **World Cup 2018:** 37 of 64 matches differ from ESPN's own shot totals by one or two shots because of inconsistencies in the feed. They are flagged `mismatch`, never hidden, and their player totals are unaffected.
- **Minutes and positions.** Minutes come from substitution and red-card clocks; there is no position data, so defenders rank low on shooting measures.
- **The site is built from the match files, not from the dbt marts.** `tests/test_warehouse_espn.py` checks that the two agree. Moving the site onto the marts is the next step.
- **Forecasts over-predict at the top end.** The scorecard on the forecast page shows how far off they are; it is not hidden.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt && pip install -e .
ruff check src tests && PYTHONPATH=src pytest -q          # lint and tests
make espn        # load new matches into DuckDB, run the ESPN dbt models and tests
make validate    # check every stored match file against the data contract
make check       # data health report, exit code 1 when something is wrong
```

Set `SHOTCAST_ROOT=s3://YOUR-BUCKET/pitchline` to use S3 (the project was first called Pitchline; the S3 prefix keeps that name so the data stays where it is). Backfills: `python -m shotcast.espn_backfill --recent 5`, or the `espn-backfill` workflow with a league and date range. Browser tests: `pip install playwright && playwright install chromium && pytest tests/e2e`.

## Data notes

ESPN endpoints are unofficial and undocumented. This repository contains code and tiny synthetic test fixtures only. The pipeline stores parsed, derived match records (teams, score, player statistics, shot events) in a private S3 bucket and does not keep or publish raw ESPN responses. The website shows derived statistics for a non-commercial portfolio project, uses no logos or photographs, and is not affiliated with ESPN or any league. Rights holders can ask for changes or removal through the contact links on the site's About page.

## Forecast model

The Forecast page predicts shots on target per player and match, and is built to be checked rather than believed.
Details and limits are in [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md).

| Part | Code | What it does |
|---|---|---|
| Walk-forward validation | `mlcore.py`, `forecast.train_and_backtest` | Four successive test periods, each predicted by a model trained only on earlier matches. |
| Candidates | `mlcore.fit` | Poisson regression, scikit-learn boosting and LightGBM (Poisson loss), against a baseline of own recent rate x minutes. |
| Gate | `mlcore.paired_bootstrap` | A model is used only if it wins most periods and its gain stays positive when whole matches are resampled. Otherwise the baseline is used and the page says so. |
| Spread | `mlcore.estimate_alpha` | Negative binomial dispersion measured out of sample, giving the chance of 1+ and 2+ on target. |
| Season ranges | `forecast.future_draws` | Rate uncertainty plus match noise. In simulation they cover 85-90% of outcomes for a nominal 80%; the older plain-Poisson ranges covered 62-87%. |
| Scorecard | `forecast.scorecard` | Saved forecasts graded after the matches: error, bias, Brier score and calibration of the probabilities. |

`tests/test_ml.py` checks the maths on simulated data with known truth: the dispersion is recovered, probabilities are calibrated, test periods never overlap or look ahead, a useless model is rejected, and the page still renders forecasts saved in the older format.

## Data quality and warehouse

The JSON match files in S3 are the system of record. Three layers sit on top of them:

| Layer | Code | What it guarantees |
|---|---|---|
| Data contract | `schemas.py` (Pydantic) | Every match file is validated when it is written and again before the site is built. A file that fails goes to `espn/quarantine/` with its reasons and is left out of every page. |
| Warehouse | `warehouse_espn.py`, `dbt/models/espn` | Matches are loaded into DuckDB incrementally: each file has a fingerprint (S3 ETag) taken from the listing, so unchanged files are never downloaded. dbt builds staging models, `dim_espn_match/team/player`, `fct_espn_player_match` (one row per player per match), `fct_espn_shot` and `mart_espn_player_season`. |
| Observability | `logs.py`, `health_check.py`, `data_quality.yml` | JSON logs in CI, one run record per job in `runs/`, and a daily check that fails the workflow (GitHub emails the owner) when no competition has a new match for 4 days, a file fails the contract, or a dbt test fails. The results are published on the site's [Data health](https://amir-mirkazemi.github.io/shotcast/health.html) page. |

dbt runs 25 tests on the ESPN models: unique and not-null keys, relationships between facts and dimensions, accepted shot outcomes, and four singular tests. Two fail the run: shots on target never above shots, and minutes between 0 and 150. Two only warn, because they flag problems in ESPN's own feed rather than in the pipeline: a team's players scoring more goals than the team's score, and repeated play ids inside one match. `tests/test_dbt_espn.py` runs the real dbt build on a fixture warehouse, including a case where bad data must make a test fail. `tests/test_warehouse_espn.py` checks that the warehouse totals equal the numbers the site shows.

```
make espn      # load new matches into DuckDB, run the ESPN dbt models and tests
make validate  # check every stored match file against the data contract
make check     # data health report, exit code 1 when something is wrong
```

Not done on purpose: the nightly job restores the previous DuckDB file from S3, so it is incremental across runs, but the site itself is still built straight from the JSON files, not from the warehouse. Moving the site's queries onto the dbt marts is the next step once the marts have run in production for a while.

## Website architecture

The site is static files on GitHub Pages: no server, no database, no framework. It is rebuilt after every nightly run.

```
S3 (one JSON per match) -> site.py (prepares data) -> Jinja2 templates -> static HTML
                                                  \-> static/ (style.css, app.js, charts.js, fonts, icons)
```

| Concern | Choice | Why |
|---|---|---|
| Markup | Jinja2 templates in `src/shotcast/templates/` | HTML lives in templates; `site.py` only prepares plain data (dicts and lists) |
| Styling | One `style.css`, navy and emerald theme, light mode via a toggle | No build step, no CSS framework |
| Type and icons | Inter (self-hosted) and a Lucide SVG sprite | No third-party font or icon requests |
| Charts | Apache ECharts (self-hosted, loaded only on player pages) for breakdowns; hand-built SVG for shot maps | Interactive tooltips where it helps, crisp SVG where positions matter |
| Behaviour | Small vanilla JS files, one per page that needs it | `app.js` is 2.6 KB gzipped |
| Tests | Pytest for the data, Playwright for the browser (`tests/e2e`) | Search, theme, tabs, news filters, charts, mobile menu, no horizontal scroll |

Frontend budget (gzipped): `style.css` 5.2 KB, `app.js` 2.6 KB, Inter 48 KB, ECharts 334 KB on player pages only.

Engineering decisions worth knowing:
- Shot-map dots, avatars (a generic shirt in the club's main colours) and stat notes are generated from data. No
  player photos, crests or sponsor logos are used.
- Fonts, icons and charts are vendored. When the repository variable `CF_BEACON_TOKEN` is set, pages also load Cloudflare Web Analytics, which counts visits without cookies and collects no personal data; without it, a page view sends nothing to a third party.
- Set the repository variable `SITE_URL` (for example a custom domain) to change the public address used in link previews and the sitemap.
- News stories are computed from the stored matches with plain statistics, not written by a language model.
- The browser tests caught a real bug (the `hidden` attribute losing to a `display` rule), which is why they exist.

Run the browser tests locally: `pip install playwright && playwright install chromium && pytest tests/e2e`.

To add screenshots: open the deployed site, save images into `docs/img/` and reference them here. (Screenshots of a
synthetic sample would show made-up numbers next to real player names, so none are committed.)

## Site features

- **Shot Notes and News**: stat stories (hat-tricks, form, shot-heavy matches, per-90 and accuracy leaders) written
  automatically from the stored matches (`notes.py`), with competition, story-type and date filters.
- **Players to watch**: cards with a club-colour shirt avatar, a mini shot map and big numbers.
- **Match Day**: live scores with the model's pre-match shots-on-target forecast under each fixture.

### How the main pages work

| Feature | Where | How it works |
|---|---|---|
| Player comparison | `compare.html` | `compare.json` (index) + `shots/{id}.json`, all built at publish time; the pair lives in the URL |
| Season and team filters | competition pages | `data/{league}.json` holds per-season, per-team rows; `league.js` re-aggregates in the browser |
| Player profile | `p-*.html` | rolling 5- and 10-match form, career by season, club and competition, club stints read from stored matches |
| Match report | `m-*.html` | result, team totals, shot maps, per-player table; forecast vs actual when a forecast was saved before kickoff |

Season boundaries roll over on 1 July. Club stints come from the stored match files, so they show moves inside the stored dates, not transfers. A player's current club is the team in his newest stored match.

---

# Where this started: StatsBomb chance-creation pipeline

Shotcast grew out of this earlier project, which is still in the repository (`dbt/` models outside `espn`, `app/`, the Airflow DAG).

**An end-to-end data pipeline that answers one question: who creates the most dangerous chances in international soccer?**

Raw match-event data goes in. A tested dbt warehouse and a small app come out.
Built with Python, AWS S3 (optional), Parquet, dbt, DuckDB, Airflow, GitHub Actions and Streamlit.

![Chance creators](docs/img/creators.png)

### What it answers

- **Who creates the best chances?** Ranked by *xG assisted per 90*: the expected-goals value of the shots a player's passes set up, adjusted for minutes played.
- **Where do they create from?** A pitch map of every pass that led to a shot.
- **Did results match the chances?** Goals scored vs. expected goals for every team.
- **Can I trust the numbers?** A data-health page shows the last pipeline run and the dbt test results.

On the 2022 World Cup (players with at least 300 minutes), Antoine Griezmann and Raphinha lead on xG assisted per 90, with Lionel Messi third; by total volume, Griezmann is first and Messi second.

### Architecture

```mermaid
flowchart LR
    A[StatsBomb open data<br/>GitHub JSON] -->|ingest: retries, backoff,<br/>validate, skip existing| B[(raw/ JSON<br/>local or S3)]
    B -->|bronze: flatten + typed schema| C[(bronze/ Parquet)]
    C -->|dbt-duckdb| D[staging]
    D --> E[intermediate<br/>shots, passes, chances, minutes]
    E --> F[marts<br/>dims, facts, leaderboards]
    F --> G[Streamlit app]
    F --> H[44 dbt data tests]
    I[Airflow DAG<br/>daily] -.orchestrates.-> A
    I -.-> B
    I -.-> D
    J[GitHub Actions CI] -.lint, unit tests,<br/>sample run + dbt tests.-> F
```

### Scale (as built)

| | |
|---|---|
| Matches | 262 (World Cups 2018 and 2022, Euros 2020 and 2024, Copa América 2024) |
| Events | 943,374 |
| Shots | 6,619 (4,637 set up directly by a pass) |
| Player-match rows | 7,960 |
| dbt | 16 models, 44 data tests, all passing |
| Speed | Raw to Parquet in about 18 s; full dbt build (models and tests) in about 4 s |

### Data quality: what is actually tested

The tests are written to catch the failures that really happen in pipelines:

- **Reconciliation:** goals rebuilt from shot events (plus own goals) must equal the official scoreline for every match. It proves nothing was lost or double counted between ingest and the marts.
- **Completeness:** every match must have events and a full 22-player starting lineup.
- **Validity:** xG must be between 0 and 1; completed passes can't exceed passes; a team can never have more than 11 players' worth of minutes.
- **Integrity:** unique keys, not-null keys, and foreign keys between facts and dimensions.
- **Early warning:** a warning (not a failure) when a team's total minutes fall well short, which usually means a red card or a lineup gap.

I checked that these tests *fail* when they should by deliberately deleting a match's events and by corrupting an xG value; both were caught.

### Design decisions

| Decision | Why |
|---|---|
| **Rerun-safe ingest** | Existing files are skipped and writes are atomic, so a rerun after a crash never duplicates or half-writes data. |
| **Retries with exponential backoff, validation before writing** | The source is a free public host. A bad or empty response is rejected instead of saved. |
| **One storage interface, two backends** | The same code runs on a laptop or in S3 (`SHOTCAST_ROOT=s3://bucket/prefix`). |
| **Parquet bronze layer with an explicit schema** | The raw JSON is deeply nested; flat, typed columns make the SQL layer simple and fast. |
| **dbt on DuckDB** | A real warehouse workflow (models, tests, docs, lineage) with no server and no cost. The S3 profile reads Parquet straight from a bucket. |
| **Staging as tables, not views** | An early version used views over relative Parquet paths and broke whenever queried from another folder. Tables make the `.duckdb` file self-contained. |
| **dbt and the pipeline in their own virtualenv inside the Airflow image** | Keeps dbt's dependencies from clashing with Airflow's pinned ones. |
| **Summary task runs even if dbt fails** | The health page always reflects the latest run, including failures. |

### Run it

```bash
python -m venv .venv && source .venv/bin/activate
make setup          # install dependencies
make all            # ingest -> bronze -> dbt build + tests -> health summary
make app            # open the Streamlit app
```

Quick version (3 matches, what CI runs): `make sample`.
Run `make help` for every target, and `make docs` for the dbt lineage graph.

**Using S3 instead of local files:** set `SHOTCAST_ROOT=s3://YOUR-BUCKET/pitchline` and
`SHOTCAST_BRONZE=s3://YOUR-BUCKET/pitchline/bronze` (the project was first called Pitchline; the S3 prefix keeps that name so existing data stays where it is), make sure your AWS credentials are available,
and run dbt with `--target s3`.

**Airflow (Docker):**
```bash
echo AIRFLOW_UID=$(id -u) > orchestration/.env
docker compose -f orchestration/docker-compose.yml up --build   # UI on http://localhost:8080
```
The DAG `shotcast_daily` runs `ingest_raw -> build_bronze -> dbt_build -> dbt_summary` every day at 09:00 UTC.

### Project layout

```
config/            which competitions to load
src/shotcast/     ingest, bronze (Parquet), storage (local/S3), health, CLI, site.py + templates/ + static/ (website)
dbt/               staging -> intermediate -> marts, generic + singular tests
orchestration/     Airflow DAG, Dockerfile, docker-compose
app/               Streamlit app
tests/             unit tests (ingest retries, idempotency, S3 via moto, bronze, DAG shape, app smoke); tests/e2e = Playwright
.github/workflows/ CI: lint, tests, sample pipeline with all dbt tests, DAG import check
```

### Known limitations (and what I'd do next)

- **Minutes are approximate.** Computed from the starting XI and substitutions; red cards aren't modelled.
- **Open data only covers selected competitions.** Widening the warehouse is one line in `config/sources.yml`, but not every league or season is available for free.
- **"Progressive pass" is a simplified definition** (documented in `int_passes.sql`), not a provider standard.
- **Next:** incremental dbt models once the data grows, a published `dbt docs` site, and a data-freshness alert from Airflow.

### Data and credit

Match data is [StatsBomb Open Data](https://github.com/statsbomb/open-data). Please read their licence and user agreement
before publishing analysis built on it; it requires crediting StatsBomb as the source.
