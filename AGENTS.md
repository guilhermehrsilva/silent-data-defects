# AGENTS.md

Instructions for AI coding agents working on `silent-data-defects`.

## Project Overview

`silent-data-defects` (`sdd`) is a DuckDB-powered data quality validator that ranks defects by downstream decision impact and emits self-verified YAML validation contracts.

## Repository Map

- `src/sdd/scan/` — 3-layer Parquet/CSV reader with cost-class query batching.
- `src/sdd/detect/` — D0–D3 detectors (footer metadata, gap-based numeric sentinels, text/date codes, structured nulls).
- `src/sdd/contract/` — `emit` and `validate` logic with two-proportion test, Bonferroni α, and self-validation.
- `src/sdd/impact/` — Evidence-tagged decision impact ladder (Level A univariate AUC, Level B1/B2 margin exposure).
- `src/sdd/cli.py` — CLI entrypoint (`python -m sdd`).
- `bench/` — Synthetic data generator and reproducible benchmarks (`evaluate.py`, `contract_check.py`, `impact_check.py`, `compare_ydata.py`).
- `reports/` — Recorded benchmark outputs and sample contracts.
- `DESIGN.md` — Deep engineering design document.

## Verified Commands

```bash
pip install -e ".[bench]"
python bench/make_data.py --rows 1_000_000 --out /tmp/sdd_test.parquet
python -m sdd profile /tmp/sdd_test.parquet --metadata-only
python -m sdd detect /tmp/sdd_test.parquet --target inadimplente
python -m sdd emit /tmp/sdd_test.parquet --target inadimplente --out /tmp/contrato.yaml
python -m sdd validate /tmp/sdd_test.parquet --contract /tmp/contrato.yaml
python bench/evaluate.py /tmp/sdd_test.parquet
python bench/contract_check.py
python bench/impact_check.py
```

## Non-Negotiable Invariants

1. **Streaming memory:** Never load full datasets into pandas/polars in `src/sdd/`; keep computation inside DuckDB streaming queries.
2. **Deterministic detection:** D1 gap tests must use exact `quantile_cont` on Layer 2 candidate columns — never parallel approximate `approx_quantile`.
3. **Self-verifying contracts:** `sdd emit` must validate the emitted contract against the reference dataset before saving.
4. **Honest evidence labels:** Every impact metric must preserve its evidence-ladder tag (`A`, `B1`, `B2`).
