<p align="center"><img src="docs/assets/banner.png" alt="silent-data-defects — Decision-impact data validator &amp; contract emitter powered by DuckDB." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-123F8F?style=flat-square&labelColor=1B2632" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/Engine-DuckDB%20%2B%20PyArrow-2563EB?style=flat-square&labelColor=1B2632" alt="DuckDB + PyArrow"/>
  <img src="https://img.shields.io/badge/5M%20Rows-25x%20Faster%20%7C%2024x%20Less%20RAM-059669?style=flat-square&labelColor=1B2632" alt="25x Faster"/>
  <img src="https://img.shields.io/badge/Precision%20%2F%20Recall-100%25%20(D0--D3)-009688?style=flat-square&labelColor=1B2632" alt="100% Precision/Recall"/>
  <img src="https://img.shields.io/badge/License-MIT-475569?style=flat-square&labelColor=1B2632" alt="MIT License"/>
</p>

<p align="center">Leia em <a href="README.pt-BR.md">Português</a></p>

Profiling is not the product. The product is **ranking data defects by how much they flip downstream decisions**, and emitting self-verified validation contracts that block regressions before they hit production models.

Traditional data-quality tools rank by prevalence (*"`income` has 12% nulls"*). `silent-data-defects` measures decision exposure (*"treating `-999` as missing moves 3.4% of accounts across the approval cutoff"*) using three streaming DuckDB scan layers at flat memory.

<p align="center"><img src="docs/assets/hld-light.png" alt="High-level architecture" width="100%"></p>

## Run locally

```bash
# 1. Install in editable mode (Python 3.11+, dependencies: duckdb, pyarrow)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[bench]"

# 2. Generate synthetic 5M-row benchmark dataset with ground-truth manifest
python bench/make_data.py --rows 5_000_000 --out data/contas.parquet

# 3. Profile, detect, emit contract, validate, and rank by decision impact
python -m sdd profile  data/contas.parquet --metadata-only   # Layer 0 (~3 ms)
python -m sdd detect   data/contas.parquet --target inadimplente
python -m sdd emit     data/contas.parquet --target inadimplente --out contrato.yaml
python -m sdd validate data/safra_nova.parquet --contract contrato.yaml
python -m sdd impact   data/contas.parquet --target inadimplente --decision-column score --decision-cutoff 0.70
```

Run the benchmark verification scripts:

```bash
python bench/evaluate.py data/contas.parquet
python bench/contract_check.py
python bench/impact_check.py
```

Or paste this into your AI coding agent:

```text
Read AGENTS.md and set up silent-data-defects locally. Generate a 1M-row synthetic dataset via bench/make_data.py, run sdd profile, detect, emit, and validate, and verify bench/contract_check.py passes.
```

## Key benchmarks (5M rows × 26 columns, 207 MB Parquet)

### Performance vs. `ydata-profiling` (`minimal=True`, no HTML rendering)

| Rows | `sdd` Layer 0 | `sdd` Full Scan | `ydata` Minimal | `sdd` Peak RAM | `ydata` Peak RAM |
|---:|---:|---:|---:|---:|---:|
| 100,000 | 0.46 s | 0.85 s | 16.77 s | 209 MB | 3,674 MB |
| 1,000,000 | 0.44 s | 1.25 s | 36.16 s | 221 MB | 4,297 MB |
| **5,000,000** | **0.40 s** | **4.80 s** | **118.90 s** | **261 MB** | **6,196 MB** |

- **25x faster runtime and 24x lower peak RAM** — `sdd` stays flat (~209–261 MB across a 50x data increase) because data is never materialized in Python.
- **100% precision / 100% recall** across D0–D3 detectors on 14 injected defects, 1 deliberate legitimate-zero trap (`qtd_produtos = 0`), and 12 clean columns (`0.0` false positives).
- **Prevalence vs. Decision Impact:** `score = 0.001` affects 4.88% of rows (4th by prevalence) yet flips **0 decisions** (drops to 10th), while `utilizacao = -1.0` affects 1.98% of rows (7th) yet is **8.16x concentrated around the decision margin** (rises to 3rd).

## Architecture

| Concern | How | Decision |
|---|---|---|
| Memory ceiling | 3-layer Parquet scan (32 KB footer → batched DuckDB → on-demand columns) | Never materializes full frames; handles datasets larger than RAM |
| Query batching | Groups expressions by cost class (cheap vs. stateful `FILTER`/quantiles) | Super-linear stateful slowdowns dropped profile latency from 28.0 s → 4.1 s |
| Non-deterministic quantiles | Uses exact `quantile_cont` only in Layer 2 for flagged columns | Eliminates parallel t-digest nondeterminism in D1 gap tests (`0.16 s/col`) |
| False alarms in contracts | Two-proportion CI test `(p_ref, n_ref)` + Bonferroni α + practical effect floor | Zero false alarms on clean 1K–1M samples while catching 6/6 drifted changes |
| Contract self-consistency | `sdd emit` validates generated contracts against the reference before writing | Prevents publishing broken PSI discrete-bin contracts |

### Repository

```text
silent-data-defects/
├── src/sdd/
│   ├── scan/             3-layer Parquet/CSV DuckDB reader & cost-class batching
│   ├── detect/           D0–D3 defect detectors (footer, numeric/text/time sentinels, structured nulls)
│   ├── contract/         Self-verified YAML contract emitter & two-proportion batch validator
│   ├── impact/           Decision-impact ladder (Level A mass × AUC, Level B1/B2 margin lift)
│   └── cli.py            CLI entrypoint (`python -m sdd ...`)
├── bench/                Data generator, ground-truth evaluator, contract & ydata-profiling benchmarks
├── reports/              Captured JSON/YAML benchmark artifacts
├── DESIGN.md             Full engineering design document & trade-off logs (PT-BR)
└── README.pt-BR.md       Full Portuguese technical report with all 6 empirical findings
```

## Links

[Architecture](ARCHITECTURE.md) · [Design doc (PT-BR)](DESIGN.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT License](LICENSE) · [Português](README.pt-BR.md)
