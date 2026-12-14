---
name: quant-guardrails
description: "Establish quantitative data, execution, and storage conventions when designing, editing, or reviewing market data, factors, backtests, trading behavior, or their storage."
---

# Quant Guardrails

Apply only the guardrails relevant to affected behavior; pure naming or documentation edits do not require auditing the full data pipeline. Existing projects follow their own `AGENTS.md` contracts.

## Correctness

- **No look-ahead bias**: historical backtests must not use data unavailable at that point in time. State lag periods when using shift/lag, and distinguish event time, availability time, signal-generation time, and execution time.
- **Adjustment and price basis**: state the adjustment method; distinguish signal-computation prices from order-execution prices.
- **Timezone**: datetimes are either all timezone-aware or all naive — never mixed.
- **Backtest realism**: account for slippage, commissions, capital constraints, margin, and liquidation risk rather than assuming infinite capital at zero cost.
- **Deployment order**: historical backtest → paper trading → small-capital live; execute only the authorized stage (writing trading code does not authorize live orders).
- **No fabricated quant logic**: do not invent factor formulas, adjustment rules, data fields, or market-vendor APIs; ask for documentation when unsure.

## Storage preferences (defaults for new decisions, not migration mandates; follow existing project conventions)

| Purpose | Choice |
|---|---|
| Business system of record: config, orders, accounts, metadata; needs transactions and relations | PostgreSQL |
| Massive historical time series: K-line, tick; append-only, read-heavy analytical queries | ClickHouse |
| Single-machine analysis, reading Parquet, fast SQL on medium data | DuckDB |
| Real-time layer: message dispatch, tick cache, cross-process state, distributed locks, rate limiting | Redis |

- Do not use Redis as the sole source of truth for authoritative business records or historical data; persist critical data durably.
- Avoid CSV beyond 100k rows unless explicitly requested; use Parquet (zstd / snappy) for local caching.

## Verification

Choose targeted checks matching the affected contracts (such as truncating input at time t to verify no look-ahead bias, asserting timezone consistency, or listing cost and slippage parameters in backtest output). Reuse existing evidence and stop once relevant checks pass rather than running every check on every task. For design-only requests, describe the required checks without running backtests or trading stages.
