# ncaa-mbb-hoops-raw
NCAA MBB Raw Data

Raw-page capture + parse pipeline for `stats.ncaa.org` men's college
basketball. Three stages: **discover** (season -> contest_ids) -> **capture**
(contest -> 3-page HTML bundle) -> **parse** (bundle -> combined per-game
JSON). Data tree lives under `<root>/mbb/` (default root = repo root):
`schedule_master.parquet`, `raw/{season}/{contest_id}.json.gz`,
`json/{contest_id}.json`.

Three further committed datasets — **schedules**, **teams**, **rosters** — ride
along for free. `discover` already fetches every team's schedule page and
`rosters` already fetches every roster page, so both trees are persisted from
those existing fetches at **zero extra HTTP**; `teams` needs no fetch at all
(it is the bundled sdv-py crosswalk). Per team the source `html` and the parsed
`json` are kept; `parquet` is the one compiled dataset per season:

```
mbb/schedules/html/{season}/{team_id}.html     mbb/rosters/html/{season}/{team_id}.html
mbb/schedules/json/{season}/{team_id}.json     mbb/rosters/json/{season}/{team_id}.json
mbb/schedules/parquet/{season}.parquet         mbb/rosters/parquet/{season}.parquet
mbb/teams/{html,json,parquet}/{season}.*
```

Every one of them carries human-readable names next to the machine ids —
schedules pair `team_id`/`opponent_id` with `team`/`opponent`, rosters pair
`player_id` with `clean_name` (display form) *and* `player` (the ALL-CAPS
`FIRST.LAST` play-by-play join key), teams pair `ncaa_team_id` with the NCAA
name, conference and `division` (constant `"I"` — the crosswalk is scoped to
the Division-I `season_divisions` id).

**These three trees are also where the ESPN identity lives.** All three are
reference data, so each carries the ESPN team id from sdv-py's
`ncaa_espn_team_crosswalk`: schedules for both sides (`espn_team_id` /
`opponent_espn_team_id`), rosters for the roster's team, teams for the team
plus ESPN's display name and mascot. The **per-game** parsed families
(`pbp`, `possessions`, `player_box`, `team_box`, `shots`, `lineups`) carry
`*_ncaa_team_id`, the player ids and the readable names — but deliberately
**no** ESPN ids: repeating a reference id on millions of play rows is bloat,
so join `teams` on `ncaa_team_id` instead. Each parsed game does ship a
two-row `teams` block with the full ESPN identity for its own two sides.

On the play-by-play side the identity pass also resolves the ten on-court
slots — `home_1`..`home_5` / `away_1`..`away_5` on `pbp` and `possessions`
each gain `{slot}_player_id` + `{slot}_clean_name` — off the same
game-scoped roster index as `player_1`/`player_2`.

## ncaa-mbb-hoops workflow diagram

```mermaid
  graph LR;
    S[stats.ncaa.org]-->A[ncaa-mbb-hoops-raw];
    A[ncaa-mbb-hoops-raw]-->B[ncaa-mbb-hoops-data];
    B[ncaa-mbb-hoops-data]-->C1[ncaa_mbb_team_ids];
    B[ncaa-mbb-hoops-data]-->C2[ncaa_mbb_schedule];
    B[ncaa-mbb-hoops-data]-->C3[ncaa_mbb_team_rosters];
    B[ncaa-mbb-hoops-data]-->C4[ncaa_mbb_rosters];
    B[ncaa-mbb-hoops-data]-->C5[ncaa_mbb_pbp];
    B[ncaa-mbb-hoops-data]-->C6[ncaa_mbb_player_box];
    B[ncaa-mbb-hoops-data]-->C7[ncaa_mbb_team_box];
    B[ncaa-mbb-hoops-data]-->C8[ncaa_mbb_lineups];
    B[ncaa-mbb-hoops-data]-->C9[ncaa_mbb_matchup_stints];
    B[ncaa-mbb-hoops-data]-->C10[ncaa_mbb_possessions];
    B[ncaa-mbb-hoops-data]-->C11[ncaa_mbb_shots];
    B[ncaa-mbb-hoops-data]-->C12[ncaa_mbb_rapm];
    B[ncaa-mbb-hoops-data]-->C13[ncaa_mbb_rapm_within_team];
```

```mermaid
flowchart TB;
    subgraph A[ncaa-mbb-hoops-raw];
        direction TB;
        A0[scripts/run_mbb_backfill.sh]-->A1[python/ncaa_mbb_01_schedules_scrape.py];
        A1[python/ncaa_mbb_01_schedules_scrape.py]-->A2[python/ncaa_mbb_02_games_scrape.py];
        A2[python/ncaa_mbb_02_games_scrape.py]-->A3[python/ncaa_mbb_03_games_parse.py];
        A3[python/ncaa_mbb_03_games_parse.py]-->A4[python/ncaa_mbb_04_rosters_scrape.py];
        A4[python/ncaa_mbb_04_rosters_scrape.py]-->A5[python/ncaa_mbb_05_datasets_build.py];
        A5[python/ncaa_mbb_05_datasets_build.py]-->A6[python/ncaa_mbb_06_xwalk_build.py];
        A6[python/ncaa_mbb_06_xwalk_build.py]-->A7[python/ncaa_mbb_98_canary_probe.py];
    end;

    subgraph B[ncaa-mbb-hoops-data];
        direction TB;
        B0[scripts/run_build.sh]-->B1[python/ncaa_mbb_01_team_ids_creation.py];
        B1[python/ncaa_mbb_01_team_ids_creation.py]-->B2[python/ncaa_mbb_02_schedule_creation.py];
        B2[python/ncaa_mbb_02_schedule_creation.py]-->B3[python/ncaa_mbb_03_team_rosters_creation.py];
        B3[python/ncaa_mbb_03_team_rosters_creation.py]-->B4[python/ncaa_mbb_04_rosters_creation.py];
        B4[python/ncaa_mbb_04_rosters_creation.py]-->B5[python/ncaa_mbb_05_pbp_creation.py];
        B5[python/ncaa_mbb_05_pbp_creation.py]-->B6[python/ncaa_mbb_06_player_box_creation.py];
        B6[python/ncaa_mbb_06_player_box_creation.py]-->B7[python/ncaa_mbb_07_team_box_creation.py];
        B7[python/ncaa_mbb_07_team_box_creation.py]-->B8[python/ncaa_mbb_08_lineups_creation.py];
        B8[python/ncaa_mbb_08_lineups_creation.py]-->B9[python/ncaa_mbb_09_matchup_stints_creation.py];
        B9[python/ncaa_mbb_09_matchup_stints_creation.py]-->B10[python/ncaa_mbb_10_possessions_creation.py];
        B10[python/ncaa_mbb_10_possessions_creation.py]-->B11[python/ncaa_mbb_11_shots_creation.py];
        B11[python/ncaa_mbb_11_shots_creation.py]-->B12[python/ncaa_mbb_99_schedule_master_creation.py];
        B12[python/ncaa_mbb_99_schedule_master_creation.py]-->B13[ops/build_rapm.py];
        B13[ops/build_rapm.py]-->B14[ops/build_rapm_league.py];
    end;

    subgraph C[sportsdataverse-data Releases];
        direction TB;
        C1[ncaa_mbb_team_ids];
        C2[ncaa_mbb_schedule];
        C3[ncaa_mbb_team_rosters];
        C4[ncaa_mbb_rosters];
        C5[ncaa_mbb_pbp];
        C6[ncaa_mbb_player_box];
        C7[ncaa_mbb_team_box];
        C8[ncaa_mbb_lineups];
        C9[ncaa_mbb_matchup_stints];
        C10[ncaa_mbb_possessions];
        C11[ncaa_mbb_shots];
        C12[ncaa_mbb_rapm];
        C13[ncaa_mbb_rapm_within_team];
    end;

    A-->B;
    B-->C;
```

`scripts/run_mbb_backfill.sh` (raw) and `scripts/run_build.sh` (data) are the drivers;
`run_autocommit.sh` commits captures as they land. Stage numbers are intended build
order, not run order.

[hoopR-mbb-raw repository (source: ESPN)](https://github.com/sportsdataverse/hoopR-mbb-raw)

[hoopR-mbb-data repository (source: ESPN)](https://github.com/sportsdataverse/hoopR-mbb-data)

[hoopR-nba-raw repository (source: ESPN)](https://github.com/sportsdataverse/hoopR-nba-raw)

[hoopR-nba-data repository (source: ESPN)](https://github.com/sportsdataverse/hoopR-nba-data)

[hoopR-nba-stats-raw repository (source: NBA Stats)](https://github.com/sportsdataverse/hoopR-nba-stats-raw)

[hoopR-nba-stats-data repository (source: NBA Stats)](https://github.com/sportsdataverse/hoopR-nba-stats-data)

[ncaa-mbb-hoops-raw repository (source: stats.ncaa.org)](https://github.com/sportsdataverse/ncaa-mbb-hoops-raw)

[ncaa-mbb-hoops-data repository (source: stats.ncaa.org)](https://github.com/sportsdataverse/ncaa-mbb-hoops-data)

[hoopR-kp-data repository (source: KenPom, dormant)](https://github.com/sportsdataverse/hoopR-kp-data)

## Setup

Run `uv sync --frozen --all-extras --all-groups` in this repo: every launcher sources
`scripts/_venv.sh`, which runs this repo's own `.venv` (`uv.lock` pins the
`sportsdataverse` commit; `PY=` overrides it). Discover + capture also need
ProxyBonanza creds in `~/.Renviron` (or `~/Documents/.Renviron`):

```
PROXYBONANZA_API_KEY=...
PROXY_PKG=...
```

The launchers read these at call time and never print or persist the raw
values. `parse` is fully offline and needs no creds.

## Run order

```sh
bash scripts/run_01_schedules.sh --season 2026  # -> mbb/schedule_master.parquet (~5.5-6k contest_ids)
                                               #    + mbb/schedules/{html,json}/2026/
bash scripts/run_02_games.sh     --season 2026  # -> mbb/raw/2026/{contest_id}.json.gz
bash scripts/run_03_parse.sh                    # -> mbb/json/{contest_id}.json
bash scripts/run_04_rosters.sh   --season 2026  # -> mbb/rosters/{html,json}/2026/
bash scripts/run_05_datasets.sh  --season 2026  # -> the season parquets + mbb/teams/
```

`run_05_datasets.sh` is fully offline (no creds, no network) and **not sharded**:
each season parquet is a single output file, so concurrent `--shard` workers
would race it. Run it once, after the sharded sweeps finish. It also re-derives
any missing per-team json from committed html, so a parser fix can be replayed
across every captured season with `--overwrite` and no re-scrape.

Wrapper drivers around that per-stage sequence:

- `scripts/run_98_canary.sh` — **pre-flight**: score each proxy vendor in
  `canary_vendors.toml` against the same small bm-verify canary (10 games x 2
  pages per vendor) and write a scorecard you pick a vendor from. Cheap and
  gentle; creds come from that file, not `.Renviron`. Run it before a campaign
  when a vendor looks degraded. (The WBB twin documents this in its
  `docs/SCRAPING_NOTES.md` stage table; this repo's notes are a dated incident
  log, so it lives here.)

- `scripts/run_mbb_backfill.sh <season>` — one-command **single-season**
  chain (discover -> capture -> parse), resumable; `CHUNK=` / `WORKERS=`
  knobs per its header.
- `scripts/run_mbb_backfill_range.sh [start] [end]` — **multi-season
  campaign** (default 2025 down to 2010), newest-first, wrapping
  `run_mbb_backfill.sh` per season: capture runs in chunked rounds (a
  fresh sticky IP each chunk) with cooldowns between rounds and after
  ban hard-stops, and up to `MAX_ROUNDS` straggler rounds per season
  before moving on. Each round parses only its requested season.
  A per-game parse failure after a clean capture gets the normal cooldown.
  A later clean round clears that season from the exit 3 summary. This
  tracks the latest run only. Inspect earlier parse logs for games already
  written with `parse_errors` since the parser skips existing files.
  Incomplete capture (including exhausted rounds) takes priority with
  exit 1. An empty raw tree after clean capture (2) or a killed worker
  (137) stops the range immediately.
- `scripts/refresh_mbb_rosters.sh` — off-season **refresh of the season just
  finished**. The daily driver saves each team's roster page once, in early
  November, so its coach records and roster are the preseason ones until this
  fetches the pages again (`run_04_rosters.sh --refresh-before DATE`), rebuilds
  the season file and commits. A page saved on or after `REFRESH_BEFORE`
  (default: the first of this month) is left alone, so an interrupted run
  resumes; a new page without the players or the coach card the saved one has
  replaces nothing. About 365 pages, one worker. Meant for the droplet crontab a
  few times between April and October, on two days in a row each time; it
  refuses to run from November to March unless `MBB_SEASON` names a season.
  Check the plan offline with
  `bash scripts/refresh_mbb_rosters.sh --print-plan`.
- `scripts/run_reference_backfill.sh [start] [end]` — reference-only
  companion to the pbp backfill: per season (newest-first) it chains
  `run_01_schedules.sh` -> sharded `ncaa_mbb_04_rosters_scrape.py` -> `run_05_datasets.sh`,
  then commits + pushes that season. Reference data is cheap (~2 pages
  per team-season vs 3 per game), so it runs first / independently of
  `run_mbb_backfill*.sh`; it does **no** pbp capture.
- `scripts/run_autocommit.sh` — incremental commit(+push) sweep of
  capture output every `INTERVAL` seconds. It stages only files whose
  mtime has settled at least `SETTLE` minutes, so an in-flight bundle
  is never committed half-flushed — safe to run **concurrently with an
  active capture**. The backfill drivers deliberately do not commit;
  this keeps the repo close to pushed during a long campaign.

Watch a running job live:

```sh
tail -f logs/capture_*.log
```

## Safe-rate rule (capture)

**The ceiling is site-wide: 2-4 workers across everything that is running**
(measured 2026-12-21). stats.ncaa.org allows about 5 new browser sessions a
minute over all our jobs together, whatever the proxy pool size. At 8 workers
on 200 separate Decodo IPs, pages per Akamai denial fell from about 20 to 2.5
within 10 minutes. The 2026-08-01 "up to 8 workers have run clean" note no
longer holds. A nightly run, a backfill and a catch-up share the same budget,
so count them together.

Each worker is a *separate process* running `run_02_games.sh` with a disjoint
`--shard i/N`, never threads inside one process:

```sh
./scripts/run_02_games.sh --season 2026                    # 1 worker (proven-safe default, ~6h)
./scripts/run_02_games.sh --season 2026 --shard 0/2 &       # 2 workers (~4h), only after 1-worker is stable
./scripts/run_02_games.sh --season 2026 --shard 1/2 &
```

A ban-suspect response is a **hard stop**, not a retry: the process exits
immediately (`BAN-SUSPECT: capture halted at contest_id=...`). Wait out the
cooldown before resuming -- do not immediately re-launch.

⚠️ On a persistent ban, the upstream `NcaaFetcher` retries across the entire
residential proxy pool with no delay before raising -- so a single
ban-detection can send a ~pool-sized burst before the scraper hard-stops.
This is bounded (the run terminates), but re-running immediately into a live
ban will re-churn the pool. On a `BAN-SUSPECT` stop, WAIT for a multi-minute
cooldown before resuming. (Follow-up: add inter-rotation backoff upstream in
sdv-py.)

## Droplet (Linux) capture

`scripts/droplet_mbb_capture.sh` is the **droplet capture launcher**, the twin
of `ncaa-wbb-hoops-raw/scripts/droplet_wbb_capture.sh`. The base runners use this
repo's own `.venv` (`scripts/_venv.sh`); this exports the
`decodo_patchright` vendor transport (the US-residential sticky port pool in
`canary_vendors.toml`, gitignored) and delegates to `run_02_games.sh`. Every
other knob stays env-only, exactly as the base runners document them. It refuses
to start without `canary_vendors.toml` or the repo `.venv`.

**It IS a cron entry point as of 2026-09-09** (`scripts/daily_mbb_scraper.sh`,
in-season only) -- the safe-rate rule above still governs the request volume
(single worker, a per-run contest cap well under the ~1200 bundles/hr measured
ceiling), it just no longer requires a human at the keyboard for it. A full
multi-thousand-contest backfill still is not a cron target -- that stays
user-run via `run_mbb_backfill.sh`/`run_mbb_backfill_range.sh`.

```sh
./scripts/droplet_mbb_capture.sh --season 2026 --max-contests 25
./scripts/droplet_mbb_capture.sh --season 2026 --shard 0/2 &   # see safe-rate rule
tmux new -s mbb './scripts/droplet_mbb_capture.sh --season 2026'   # survive SSH loss
tail -f logs/capture_<ts>.log
```

## Resume story

Every stage is idempotent and re-runnable:

- **discover** merges new contest_ids into the existing `schedule_master.parquet`
  (and checkpoints each swept team page under `mbb/.discover/{season}/`, so an
  aborted sweep resumes instead of restarting).
- **capture** resume is **file-exists based**: a contest is skipped iff its
  `mbb/raw/{season}/{contest_id}.json.gz` bundle is already on disk. The
  master's `captured` column is vestigial (always `False`) — see
  `docs/SCRAPING_NOTES.md` §5. Re-running after a ban-suspect stop (or a plain
  interruption) picks up where it left off.
- **parse** skips any contest_id that already has a `mbb/json/{contest_id}.json`
  output; re-running only parses newly captured bundles.

So `bash scripts/run_01_schedules.sh --season 2026 && bash scripts/run_02_games.sh --season 2026 && bash scripts/run_03_parse.sh`
is safe to re-run wholesale after any interruption.

## Status

The `python/` package (league-binding shims over the shared
`sportsdataverse.scrape.ncaa` engine, sdv-py #328/#330) is complete and
validated offline. **The reference backfill HAS run live**: schedules,
rosters and teams for 2010-2026 are committed under `mbb/`. **The pbp
capture is in progress** -- see `docs/RESUME.md` for the current
season-by-season count (56,039/100,037 games as of the last recorded
checkpoint) and where to resume it.

## Phase 2: the season `-data` builder

The season `-data` builder lives in the sibling repo
`../ncaa-mbb-hoops-data` (package `ncaa_mbb_data_build`), mirroring
`../ncaa-wbb-hoops-data`. It ingests this repo's committed `mbb/` tree over
HTTP from `main`, which is why the data tree must stay committed (see
`.gitignore`).

## Repository layout

<!-- BEGIN GENERATED: layout -->

```
ncaa-mbb-hoops-raw/
├── canary_out/
├── docs/   # explainers, model reports and dataset docs
├── logs/   # per-run logs (gitignored where large)
├── mbb/
│   ├── json/
│   ├── raw/
│   ├── rosters/
│   ├── schedules/
│   ├── team_rosters/
│   ├── teams/
│   └── xwalk/
├── python/   # Python pipeline stages, numbered in build order
│   ├── ncaa_mbb_raw_scrape/
│   ├── ncaa_mbb_01_schedules_scrape.py
│   ├── ncaa_mbb_02_games_scrape.py
│   ├── ncaa_mbb_03_games_parse.py
│   ├── ncaa_mbb_04_rosters_scrape.py
│   ├── ncaa_mbb_05_datasets_build.py
│   ├── ncaa_mbb_06_xwalk_build.py
│   └── ncaa_mbb_98_canary_probe.py
├── scripts/   # bash drivers (the daily/weekly entry points)
│   ├── droplet_mbb_capture.sh
│   ├── refresh_mbb_rosters.sh
│   ├── run_01_schedules.sh
│   ├── run_02_games.sh
│   ├── run_03_parse.sh
│   ├── run_04_rosters.sh
│   ├── run_05_datasets.sh
│   ├── run_98_canary.sh
│   ├── run_autocommit.sh
│   ├── run_mbb_backfill.sh
│   ├── run_mbb_backfill_range.sh
│   └── run_reference_backfill.sh
└── tests/   # test suite
    ├── fixtures/
    ├── test_01_schedules.py
    ├── test_02_games.py
    ├── test_03_parse.py
    ├── test_05_datasets.py
    ├── test_06_xwalk.py
    ├── test_98_canary.py
    ├── test_bundle.py
    ├── test_identity.py
    └── test_stage_numbering.py
```

<!-- END GENERATED: layout -->

## Reports & explainers

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| [Resume the NCAA basketball backfill](docs/RESUME.md) | explainer | 2026-08-11 |
| [stats.ncaa.org scraping — everything we know](docs/SCRAPING_NOTES.md) | explainer | 2026-08-12 |

<!-- END GENERATED: reports -->

## Automation & status

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![orphan_scripts.yml](https://github.com/sportsdataverse/ncaa-mbb-hoops-raw/actions/workflows/orphan_scripts.yml/badge.svg)](https://github.com/sportsdataverse/ncaa-mbb-hoops-raw/actions/workflows/orphan_scripts.yml) | on push / PR / dispatch | 2026-08-21 |
| [![tests.yml](https://github.com/sportsdataverse/ncaa-mbb-hoops-raw/actions/workflows/tests.yml/badge.svg)](https://github.com/sportsdataverse/ncaa-mbb-hoops-raw/actions/workflows/tests.yml) | on push / PR / dispatch | 2026-08-21 |

<!-- END GENERATED: status -->

## Consumers

The packages that read what this repo produces:

- **R:** [hoopR](https://hoopR.sportsdataverse.org) — docs at <https://hoopR.sportsdataverse.org>
- **Python:** [`sportsdataverse (mbb_ncaa engine)`](https://github.com/sportsdataverse/sportsdataverse-py) — docs at <https://py.sportsdataverse.org>

## Stage inventory

Every numbered pipeline stage in `python/` (auto-listed; run subsets with the `scripts/*.sh` drivers by number or name):

- `python/ncaa_mbb_01_schedules_scrape.py`
- `python/ncaa_mbb_02_games_scrape.py`
- `python/ncaa_mbb_03_games_parse.py`
- `python/ncaa_mbb_04_rosters_scrape.py`
- `python/ncaa_mbb_05_datasets_build.py`
- `python/ncaa_mbb_06_xwalk_build.py`
- `python/ncaa_mbb_98_canary_probe.py`

## License

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
