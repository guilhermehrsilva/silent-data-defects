# Architecture Overview

![High-level architecture](docs/assets/hld-light.png)

## Three-Layer Scan Architecture

1. **Layer 0 — Parquet Footer (`3 ms` on 5M rows):** Reads ~32 KB of Parquet metadata to extract exact null ratios, min/max bounds, constant columns, and multi-file schema drift with zero row scans.
2. **Layer 1 — Cost-Class Batched Aggregates (`5.1 s` on 5M rows):** Separates cheap I/O-bound aggregates from stateful expressions (`FILTER`, `approx_top_k`) to avoid super-linear query degradation while maintaining flat ~261 MB peak RAM.
3. **Layer 2 — Deterministic On-Demand Precision (`0.16 s/col`):** Runs exact `quantile_cont` and gap checks only on columns flagged by Layer 1, guaranteeing deterministic verdicts across thread counts.

## Contract & Impact Subsystems

- **Contract Emitter (`src/sdd/contract/`):** Computes empirical discrete-bin distributions on the reference dataset and verifies the emitted YAML contract against the reference before persisting. Validation uses a two-proportion CI test with Bonferroni correction and a practical effect floor.
- **Impact Ladder (`src/sdd/impact/`):** Ranks defects by `Level A` (`mass × 2|AUC - 0.5|`) and `Level B1/B2` (exact inversion rate / decision-margin concentration lift).

For the complete design rationale, mathematical choices, and empirical corrections, see [`DESIGN.md`](DESIGN.md) and [`README.pt-BR.md`](README.pt-BR.md).
