# Handover: Long-Term Regime Monitor

Notes for whoever takes over the dashboard. The README covers how the code works; this file covers
what it takes to keep it running, what has already been decided, and what is still open. It was
written on 13 December 2026.

## Where it stands

- **Data frozen as of 29 November 2026.** That was the last full refresh and publish. Bloomberg
  series stop at 4–5 November because the terminal was not connected that day.
- **Latest call (October 2026):** HGHI 77%, stagflation 13%, goldilocks 7%, hard landing 4%.
  The newest month leans high on inflation because some October inputs (M2, house prices) were
  not yet out when it was scored. With September's values carried forward, stagflation reads
  about 9%. Expect October to settle once those prints land.
- **Backtest:** the call named the right regime 70% of the time on average, each episode left out
  in turn (episode bootstrap range about 56–84%). The current regime continuing scores 34%; chance
  is 25%.
- **Pages on the hosted app:** Dashboard, Regime explorer, Turning points, Regime history,
  Methodology, Control room, Bench. Hidden (reachable by URL only): `/energy`, `/twin`, `/forecast`.
  Only framework v2 is shown; v1 stays in the config for the twin and the bench's v1 rows.

## First hour

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
$env:MACRO_REGIME_DB = "$env:LOCALAPPDATA\macro-regime\regime.duckdb"   # keep the store out of OneDrive
python ingest.py demo
streamlit run app.py
```

That gives every page on invented data. `python -m pytest tests/ -q` should pass.

## Data sources and what you need

| Source | Used for | What you need |
|---|---|---|
| Macrobond | Almost every series (default in `config/sources.yml`) | A Macrobond licence, Windows, Macrobond Analysis installed and signed in, `pip install macrobond-data-api` |
| FRED / ALFRED | Fallback for any series with `use: fred`; the turning points page | Free `FRED_API_KEY` |
| Bloomberg | Six series: SPX_CAPEX_3FY (scored in v2, 6.25% of growth), CDS5Y_US, HYOAS, SPX_RETL, SPX_CONS, SPX_ENERGY_CAPEX_3FY (v1 only) | A terminal logged in on the same machine, `blpapi` |
| Capital IQ | One optional series; not needed for v2 | `python ingest.py ciq-login`, then `ciq-probe` before any backfill |
| Public sites | Turning points (`ingest.py watch`: BEA via FRED, Census BTOS, Ramp AI Index) and energy (`ingest.py energy`: EIA, Epoch AI) | Nothing |

The real store lives at `%LOCALAPPDATA%\macro-regime\macrobond.duckdb`. To build it from nothing:

```powershell
$env:MACRO_REGIME_DB = "$env:LOCALAPPDATA\macro-regime\macrobond.duckdb"
python ingest.py backfill     # every series, with its stored vintages
python ingest.py truth        # the answer key's inputs
python ingest.py watch
python ingest.py energy       # slow the first time
python ingest.py coverage     # check nothing is missing
```

## Monthly routine

1. Stop the Streamlit app first. DuckDB allows one writer, so `ingest.py` fails if the app holds
   the file.
2. Refresh: `python ingest.py sync`, then `watch` and `energy`. Connect the Bloomberg terminal
   first if you want its series current.
3. `python ingest.py coverage`, then open the dashboard locally and read the call. Check the newest
   month against the one before; a jump often means some inputs for the newest month are missing.
4. Publish: `python ingest.py --db "%LOCALAPPDATA%\macro-regime\macrobond.duckdb" publish --allow-licensed`.
   This force-pushes the snapshot to the repo's `data` branch and appends the call to `calls.csv`.
   The hosted app picks it up within about ten minutes.
5. After any code push, check CI: `gh run list -L 1`.

## Publishing and licensing

- The repo and the app are public, so a publish redistributes the data.
- The six Bloomberg series above go out under the vendor's approval for a public, transitory app.
  That approval is why publish needs `--allow-licensed`, and the manifest records each use.
- **Any new Bloomberg or Capital IQ series is a new redistribution decision.** Get sign-off before
  adding one to a published config. Macrobond terms also need checking before its data appear
  anywhere other than your own machine.
- The judgement log is never published. Anything saved in the Judgement tab on the hosted app is
  lost when the app restarts.
- Global Trade Alert: free tier, non-commercial use, attribution "Source: Global Trade Alert,
  [Month Year]". Its terms bar scraping the site; the API is the only allowed route.

## The live call log

`calls.csv` on the `data` branch records every published call with the config and code
fingerprints. It is the only grade of the model on data it was not tuned against: each row's
outcome is known about three years and four months later. Publish merges the log already on the
branch with the local copy and refuses to run if the branch cannot be read. **Keep it**: whenever
the repo moves, carry the `data` branch across (see below) so the log continues.

## Repos and hosting

- **This repo** (su198-hub/regime-monitor) is private. It holds the code and a copy of the `data`
  branch as of the 29 November snapshot, so the call log is already here.
- **The hosted app** still runs from the old public repo (su198-hub/macro-regime) and reads its
  data from that repo's `data` branch. It keeps working as long as that repo stays public.

The hosted app downloads its snapshot from `raw.githubusercontent.com`, which serves public repos
only. So a publish from this private repo updates the copy here but not the hosted app. To host
from your own repo:

1. Use a public repo, or give the app another place to download the snapshot from. A private repo
   needs code changes: a token and an authenticated download in `views/common.py` and
   `src/snapshot.py`.
2. Carry the `data` branch across so the call log continues:
   `git push <new-remote> origin/data:refs/heads/data`.
3. Change the two places that name the old repo: `REPO_URL` in `views/common.py` and the
   `MACRO_REGIME_DATA_URL` example in the README.
4. Streamlit Community Cloud: create an app from the repo (branch `main`, file `app.py`,
   Python 3.12) with the secrets `MACRO_REGIME_DATA_URL =
   "https://raw.githubusercontent.com/<owner>/<repo>/data"` and `MACRO_REGIME_SEED_DEMO = "1"`.
5. CI runs from `.github/workflows/tests.yml` with no secrets. `sync.yml` is manual and needs a
   `FRED_API_KEY` repository secret if you ever use it.

## Things that have bitten before

- **Pinned dependencies.** `requirements.txt` is a full lock for Python 3.12, the same set the
  hosted app boots with. A local environment on another Python version can pass tests that CI
  fails. In October 2026 an unpinned DuckDB 2.0 broke the hosted app and CI failed for 15 pushes
  before anyone noticed. The weekly "latest" CI job is the early warning before moving the pins.
- **Hosted app keeps old modules.** A push re-runs page files but kept imported modules and caches.
  `app.py` now stamps the code and purges both on any change; keep that guard.
- **`st.html` strips inline SVG.** Charts go in as data-URI `<img>` tags (see `ui.radar_svg`).
  Neither problem shows in AppTest, so check new visuals in a real local server pointed at the
  data branch.
- **`data/regime.duckdb` is a small stub.** Point `MACRO_REGIME_DB` at the real store.
- **The twin** has its own store: stop the app, then
  `python ingest.py --db "%LOCALAPPDATA%\macro-regime\macrobond.duckdb" twin-build`.

## Settled decisions (reopen only with a new idea)

The evidence for and against every candidate indicator is in `config/bench.yml`.

- **Persistence is 6 months.** Three grades marginally better; 6 was chosen because it is easy to
  explain and the difference is within the noise.
- **Drivers and salience.** Growth and inflation count 1.0; stance, credibility, fiscal and reforms
  0.5. Credibility was split out of monetary policy in October 2026 because the two move
  independently.
- **Credibility reads inflation upswings only** (since 19 November 2026). Plain volatility scored
  Volcker's disinflation as instability.
- **Trend-relative credibility** was tested on 30 November 2026 (several variants and cut-off
  years). None helped. The 1981–87 misses come mostly from the inflation driver's backward
  windows, which still held 1979–81.
- **Reform candidates.** Two batches tested on 2 November 2026. Only the World Bank governance
  score was adopted. Tariffs, trade uncertainty, public investment, tax rates and others failed
  on rationale or history.
- **Judge a new indicator on its economic rationale first**: is there a signed causal chain to
  the three-year outcome, and does it add something the set lacks? Test it at the lag its channel
  implies. When grading an addition, keep each driver's share fixed by splitting it.

## Known limitations

- Rewinding the dashboard stops in 2020 for v2, because Macrobond stores most vintages from then.
  Loading ALFRED's revision history would take it back decades.
- The grade uses today's revised data, and the settings were chosen while looking at the same
  grade, so it flatters the model somewhat.
- Very confident calls (above 80%) have done worse, mostly the 1995–97 calls.
- Fiscal and reforms barely move the three-year grade; they are kept for what they measure.
- Quarterly and annual series are forward-filled, so those indicators move in steps.

## Open items

- **Indicators awaiting a decision:** WJP regulatory enforcement (fits, call unchanged); OECD
  government-funded R&D (right rationale, but it lowers the real-time grade from 64% to 53%).
- **Turning points page:** bust case studies (Japan, Korea, 2000–01), a goldilocks-side gauge, and
  the NY Fed term premium (needs publish sign-off).
- **Forecast page** (`/forecast`): hidden and unfinished.
- **Energy page** (`/energy`): hidden, work in progress.
- **Other countries:** Japan, Germany and the UK are listed as planned in `config/countries.yml`.
  The README's "Adding a country" section explains what does not carry over from the US.
- **Scheduled refresh:** off. Macrobond's COM client needs Windows, so a schedule means Windows
  Task Scheduler on the desk machine.
