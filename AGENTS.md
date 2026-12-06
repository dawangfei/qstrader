# AGENTS.md

QSTrader: schedule-driven backtesting engine for long/short equity & ETF
strategies. Python >=3.9 (hatchling build), numpy>=2.0, pandas>=2.2.
`pyproject.toml` is the source of truth; `.travis.yml` is stale (CI lists
Python 3.6-3.9) and is the only CI config.

## Commands

The package is usually NOT pip-installed in the working env, so imports must
resolve to the local checkout:

- Full suite (from repo root): `python -m pytest tests` or
  `PYTHONPATH=. pytest tests` (151 tests, <1s, no network/services needed).
  Bare `pytest` fails with ~28 collection errors (`No module named qstrader`)
  — and if an old `qstrader` *is* pip-installed, bare `pytest` would silently
  test the installed copy instead of the checkout.
- Single file/subset: `python -m pytest tests/unit/signals/test_sma.py`
- Lint (CI's exact command; the ignore list exists in no config file):
  `flake8 --ignore E501,F501,W504 tests qstrader`
- Coverage: `pytest --cov=qstrader/`; `.coveragerc` excludes
  `pragma: no cover` and `raise NotImplementedError`.

## Environment facts

- Runtime deps are declared twice and have already drifted: `pyproject.toml`
  has `click>=8.1`, `requirements/base.txt` has `click>=8.0`. Bump both
  together; test deps live in `requirements/tests.txt`.
- The whole test suite needs only numpy/pandas/pytest. `click` is imported
  only by `scripts/static_backtest.py`; `matplotlib`/`seaborn` only by
  `qstrader/statistics/tearsheet.py`; no test imports any of them.

## Architecture

- `qstrader/trading/backtest.py::BacktestTradingSession` is the high-level
  entrypoint: wires SimulatedExchange -> BacktestDataHandler ->
  SimulatedBroker -> DailyBusinessDaySimulationEngine (hardcoded daily
  bdays) -> rebalance schedule -> `QuantTradingSystem`.
- `qstrader/system/qts.py::QuantTradingSystem` runs once per rebalance
  event, chaining: alpha model -> optional risk model -> portfolio
  construction (`portcon/`: optimiser + order sizer) -> execution ->
  broker.
- Module map: `alpha_model/`, `signals/`, `portcon/`, `broker/` (portfolio,
  fee models, positions), `execution/`, `data/`, `statistics/` (tearsheet +
  JSON), `system/rebalance/` (buy_and_hold, daily, weekly, end_of_month).
- `examples/*.py` are runnable API references (`python sixty_forty.py` with
  CSVs on disk).

## API gotchas

`BacktestTradingSession.__init__` raises `ValueError` unless kwargs match:

- `rebalance='weekly'` (the default) requires `rebalance_weekday`, e.g.
  `'WED'`.
- `long_only=True` requires `cash_buffer_percentage`; `long_only=False`
  (default) requires `gross_leverage`.
- Valid `rebalance` values: `buy_and_hold`, `daily`, `weekly`,
  `end_of_month`.

Other contracts:

- Assets are type-prefixed strings: `'EQ:SPY'`. Only equities are
  supported (hardcoded in several modules).
- Price data: Yahoo-Finance-format CSVs via `CSVDailyBarDataSource`. With
  the default `adjust_prices=True` an `Adj Close` column is REQUIRED
  (raises otherwise). Bars become two rows per day, timestamped 14:30 /
  21:00 UTC; bid == ask (no spread modelled).
- `QSTRADER_CSV_DATA_DIR` selects the data directory (falls back to `.`).
  Examples/CLI need CSVs like `SPY.csv`, `AGG.csv` downloaded manually.
- Backtests print per event; silence with
  `qstrader.settings.set_print_events(False)` (module-global flag).

## Testing notes

- `tests/integration/trading/test_backtest_e2e.py` asserts hardcoded exact
  floats and compares broker history to
  `tests/integration/trading/fixtures/*.dat`. Any change to
  broker/fee/order-sizing math requires regenerating those expectations.
- The `etf_filepath` fixture (in
  `tests/integration/trading/conftest.py`) points at that fixtures dir.
- `tests/conftest.py` provides a `helpers` fixture:
  `assert_order_lists_equal` compares orders ignoring generated IDs.

## Packaging

- Hatchling backend; no console entry points — the CLI only runs as
  `python scripts/static_backtest.py --start-date ... --allocations
  "SPY:0.6,AGG:0.4" ...`.
- `CHANGELOG.md` is maintained manually per release; `MANIFEST.in` includes
  README/LICENSE/CHANGELOG.
- `dockerfiles/` holds stale per-distro Dockerfiles (bionic/centos8/
  focal/fedora33) referenced by no build script.
