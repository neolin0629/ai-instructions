# Template: Python Coding Standards (project level)

**Usage**: material for the `python-bootstrap` skill. Adapt relevant sections into the target project's `AGENTS.md`; this file is not loaded on its own.

**Relation to global**: language conventions and `uv` live in `~/.gemini/AGENTS.md`; storage tiers and quant guardrails live in the `quant-guardrails` skill. Neither is repeated here. This template covers implementation-level standards only.

---

## Tech Stack Defaults (new projects only; existing projects keep their own)

- Python 3.10+, `from __future__ import annotations` as the first statement — after the module docstring when there is one
- Prefer Polars / DuckDB for data processing; keep pandas for small data and compatibility
- Use FastAPI when a backend service is needed

## Basics

- Format and lint: `ruff format`, `ruff check`
- Type hints: required on all public API signatures and cross-module call boundaries
- Docstrings: Google style for public modules, classes, and core functions; core functions state time / space complexity
- Minimal reproduction: prefer package tests over adding dummy-data `__main__` blocks to every library module; never displace a real CLI or service entry point

## Data Integrity

- `NaN` / `Inf` / division-by-zero / empty DataFrames must be handled explicitly — no silent drop or fillna; the strategy gets a comment
- Type consistency: use `Decimal` for monetary/capital amounts per project contracts; follow schema contracts or consistent float precision for numeric columns; keep instrument codes as `str` (preserving leading zeros)
- Index and ordering: explicitly check `is_monotonic_increasing` and duplicates before operating

## Performance (highest priority first)

1. Vectorize first (Pandas / NumPy / Polars). No `.iterrows()` or row-level loops on large DataFrames
2. Avoid `apply`; use `.shift()` / `.rolling()` / `np.where` / `pl.col(...).over(...)`
3. When a loop is unavoidable, `numba.jit(nopython=True, cache=True)` is the default choice — but if numba isn't already a project dependency, say so and get agreement before adding it
4. For large datasets, assess peak memory and chunk if necessary
5. Beyond ~1M rows, default to Polars or DuckDB
6. Benchmark hot paths with `time.perf_counter()` before and after — not `time.time()`, not by feel

## Logging and Exceptions

- No `print()`; use `logging` or `loguru`. Temporary debug output is removed immediately
- Levels: `DEBUG` dev previews / `INFO` business milestones / `WARNING` expected anomalies / `ERROR` system interruptions
- Log messages in English with structured fields: `logger.info("backtest_done", extra={"strategy": name, "sharpe": s})`
- Catch around network requests, APIs, and file IO only where there is a recovery strategy or context worth adding to the error — otherwise let it propagate. Catching to log-and-continue hides failures. In parallel execution one failed task must not crash the main thread
- No bare `except:` and no `except Exception: pass`

## Testing and Dependencies

- Coverage follows repository/CI config; when unconfigured, cover core logic and edge cases proportionally to risk without writing assertion-free tests to pad coverage
- Tests cover normal inputs, edges (empty, single element, extremes), and abnormal inputs (NaN / Inf)
- When randomness is involved, fix `random.seed` and `np.random.seed`
- Run relevant tests during iterations; before reporting done, run checks covering the affected surface, and run the full suite only for broad changes or when repository/CI gates require it
- Dependencies go through `pyproject.toml` with dev separated from runtime: `uv sync` / `uv add` / `uv add --dev` / `uv run` / `uv lock`

```bash
uv run pytest tests/ -v --cov=src
uv run ruff format <changed files>
uv run ruff check <changed files> --fix
```

`--fix` is scoped to the files the task touched. Running it across `src/` rewrites code outside the task, which makes the diff unreviewable.

## Output Conventions

- Code first, then explain the key points
- Annotate implicit assumptions in comments: `# Memory heavy: peak ~2GB on 10M rows` / `# Assumes df is sorted by datetime` / `# Not thread-safe` / `# Requires ClickHouse v23.8+`
- Give verification commands after changes
