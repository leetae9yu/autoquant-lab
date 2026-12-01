# autoquant-lab

`autoquant-lab` is an offline research harness that adapts the DDQM2 dynamic factor-allocation idea to U.S. equities. It builds point-in-time monthly equity panels from local data, forecasts factor long-short returns from macro and market features, converts the forecasts into factor weights, and evaluates walk-forward out-of-sample portfolios.

The project is inspired by Samsung Securities' DDQM/DDQM2 research. It is not a reproduction of their Korean-market setup: the universe, data sources, macro features, factor definitions, and evaluation protocol differ.

**This repository contains code and documentation only.** It contains no market data, no results derived from licensed data, and no credentials. To run the full pipeline you need your own licensed access to the data listed below.

## Pipeline

1. Prepare a monthly `(date, security)` panel from local exports.
2. Build feature families with point-in-time lag controls.
3. Compute stock-level factor scores from the EQR factor registry.
4. Convert factor scores into next-month factor long-short returns.
5. Train one CPU-friendly model per factor (baseline mean, ridge, elastic net, random forest, extra trees, LightGBM).
6. Convert predicted factor returns into non-negative factor weights.
7. Evaluate weighted factor-return portfolios and DDQM2-style stock-score QSpread portfolios (long/short or long-only, quantile `q` as a research axis).
8. Record manifests, metrics, and reports locally.

Each `formation_date` is one monthly rebalance; labels use the next-month forward return, and every model is fit only on data available before the formation date.

## Data you must supply

The loaders expect local exports that you obtain under your own license:

- CRSP monthly stock file, Compustat fundamentals, and I/B/E/S (for example through WRDS). See `docs/crsp_requirements.md`, `docs/compustat_requirements.md`, `docs/ibes_requirements.md`, and `docs/wrds_manual_export_guide.md` for the required fields.
- FRED macro series (`FRED_API_KEY` in `.env`, see `.env.example`).

Put the exports under `data/` (ignored by git). Nothing in `data/`, `experiments/`, `reports/`, or `site/` is tracked.

## Usage

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src:. python -m pytest -q
```

Render the planned DDQM2 ablation commands without executing them:

```bash
PYTHONPATH=src:. python scripts/eqr_plan_ddqm2_ablations.py --format commands --limit 8
```

Run one experiment from prepared local artifacts:

```bash
PYTHONPATH=src:. python scripts/eqr_run_ddqm2.py \
  --config configs/server_full.yaml \
  --run-id example_q20 \
  --quantile 0.20 \
  --model lightgbm \
  --factor-universe selected_13_global_local \
  --macro-feature-design ddqm2_25x3_us_macro \
  --portfolio-surface stock_score_qspread_ddqm2 \
  --evaluation-mode walk_forward \
  --factor-score-chunk-dates 12 \
  --min-weight 0.03
```

Dry-run the factor-router matrix (no heavy runs launched):

```bash
SMOKE_DIR="$(mktemp -d)"
PYTHONPATH=src:. python scripts/eqr_run_full_long_short_matrix.py \
  --dry-run --models baseline_mean --quantiles 0.30 \
  --factor-counts 7 13 \
  --factor-selection-policies selected_13_global_local local_only global_only quota category_capped \
  --global-local-quotas 6:7 --category-caps 3 \
  --macro-feature-designs ddqm2_25x3_us_macro \
  --min-weights 0.00 0.01 --max-runs 10 \
  --output-dir "$SMOKE_DIR/runs" --report "$SMOKE_DIR/report.md" --ledger "$SMOKE_DIR/ledger.json"
```

The matrix runners execute one heavy run at a time and use partitioned feature preparation and chunked factor scoring, so a full panel fits on a small-memory machine.

`scripts/eqr_ci.py` runs the local checks in order: tests, raw-data offline guard, config validation, panel presence, ledger tests, site validation, secret scan, and offline-only guard.

## Limitations

- Backtests do not fully model slippage, market impact, capacity, tax-lot accounting, or borrow constraints. The cost and tax settings are simplified sensitivity lenses, not tax advice.
- Results depend on the licensed data you supply and are not published here.
- This is a research scaffold, not investment advice or a deployable strategy.

## License

MIT for the code in this repository. See [LICENSE](LICENSE). The license does not cover any third-party data.
