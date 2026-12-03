# Contributing

Contributions to `silent-data-defects` are welcome!

## Development Workflow

1. Fork the repository and create a branch from `main`.
2. Read [AGENTS.md](AGENTS.md) and [DESIGN.md](DESIGN.md) before modifying scan, detection, or contract logic.
3. Verify benchmarks and self-checks pass after your changes:
   - `python bench/contract_check.py`
   - `python bench/impact_check.py`
   - `python bench/evaluate.py <dataset.parquet>`
4. Keep changes free of full-frame materialization in Python memory.
