> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Volatility Lab

[![CI](https://github.com/pankagsaini/volatility-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pankagsaini/volatility-lab/actions/workflows/ci.yml)

This repository covers NIFTY and BANKNIFTY options research, broker-data monitoring, and historical and paper strategy evaluation.

The public website is **[volatilitylab.in](https://volatilitylab.in)**: a static GitHub Pages application backed by read-only Apps Script snapshots. The Python package provides research tooling, data collection, and an optional HTTP API.

## Local development

The project is tested with Python **3.11–3.13**; Python 3.11 is the default development version.

```sh
python -m venv .venv
# Activate .venv using your shell's activation command.
python -m pip install uv==0.13.8
uv sync --locked --extra dev
python -m volatility_lab --health
```

Preview the website with `python -m http.server 8000 --directory docs`. Open `http://localhost:8000`. The health command inspects local research data.

Do not commit credentials. See [configuration and deployment](handbook/deployment.md) before connecting a broker.

## Validation

```sh
python -m pytest
ruff check volatility_lab/ scripts/ pyproject.toml
node scripts/test_live_connection.cjs
node scripts/test_frontend.cjs
node scripts/test_pricing_policy.cjs
```

Tests live under `tests/unit`, `tests/integration` and `tests/smoke`. CI builds a wheel, installs it in a clean environment, checks browser calculations and enforces root/`docs` HTML parity.

## Data and pricing

- Black-76 first looks for a fresh future with the **exact option expiry**; if that is unavailable, synchronized ATM call/put books may provide a synthetic forward.
- Synthetic pricing requires both spreads to be **strictly below 3% of midpoint**. Otherwise, the system uses dividend-aware BSM with verified inputs.
- Rates come from RBI's 91-day T-bill auction yield, and dividends come from dated NSE index factsheets. Missing inputs receive no invented defaults.
- Model IV remains separate from broker-captured historical IV. Missing observations remain missing.
- A past capture gap does not disable later complete, fresh snapshots.

For custom replay rules and dataset refresh instructions, see [Custom backtests](handbook/custom-backtests.md).

## Documentation

Start with the **[documentation index](handbook/README.md)** for architecture, deployment, data flow, operations and audit status. `docs/` contains the published website artifact.

The software is for research and paper evaluation. Model results are estimates and do not guarantee trading outcomes.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
