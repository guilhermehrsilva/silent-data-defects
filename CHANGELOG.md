# Changelog

All notable changes to `silent-data-defects` are documented here.

## [0.1.0]

### Added
- 3-layer Parquet/CSV DuckDB scan engine with cost-class expression batching (`265c073`).
- D0–D3 defect detectors achieving 100% precision/recall on 14 injected defects with 0.0 false positives (`265c073`).
- Self-verified YAML contract emitter (`sdd emit`) and two-proportion CI batch validator (`sdd validate`).
- Decision-impact ranking ladder (`sdd impact`, Levels A, B1, B2) and reproducible benchmarks vs. `ydata-profiling`.
- MIT license (`a876b81`).
- English-first README, HLD diagram, `ARCHITECTURE.md`, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `README.pt-BR.md`.
