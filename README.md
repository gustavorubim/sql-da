# SQL Deep Agent — Synthetic Finance Variance Analyzer

A deterministic SQLite-based finance variance research demo. It computes month-over-month financial drivers and data-quality exceptions, traces them through YAML-defined lineage, and optionally uses LangChain Deep Agents with Gemini to review the narrative.

## Example: March vs. February 2026

The bundled fictitious SaaS company demonstrates expansion/churn, cost/mix changes, payroll changes, duplicate vendor bills, stale invoices and reconciliation gaps.

| Metric | February | March |
| --- | ---: | ---: |
| Revenue | 142,000 | 217,000 |
| Gross margin | 113,440 | 166,440 |
| Net income | −69,560 | −125,560 |

These are synthetic fixture values documented by the original implementation, not business performance or investment advice. Deterministic SQL calculates the evidence before model review.

## Run the demo

Install [uv](https://docs.astral.sh/uv/) and use the checkout's Python 3.13 setting.

```bash
uv sync --locked --no-editable
uv run sql-da init-demo-db --config configs/demo.yaml
uv run sql-da validate-lineage --lineage configs/lineage.yaml
uv run sql-da analyze --config configs/demo.yaml --period 2026-03 --compare-to 2026-02
```

Use a fresh environment without Gemini credentials or an existing .env for the local-only path. Live Gemini review is optional and requires a local key. The deterministic path continues and records skipped live review when credentials are absent.

Output: `variance_report.md`, `variance_evidence.json`, and CSV/JSON agent traces under `reports/<run_id>/`.

## Scope and documentation

The SQL tools are read-only and bounded. The demo database is synthetic; never commit actual financial statements, data stores, tokens, or model traces with sensitive content. Live provider calls may transmit configured analysis context.

- [Full guide](docs/user-and-developer-guide.md) — model settings, lineage, calculations, data quality, trace and reward.
- [Migration guide](general_migration.md) — adapting to another SQLite schema.
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md).

A separate [sql-deepagent](https://github.com/gustavorubim/sql-deepagent) uses a script-first variance runtime and a different synthetic warehouse. Do not assume either is a drop-in replacement.

No standalone repository license is currently declared; confirm reuse rights with the maintainer.
