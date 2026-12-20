# Lumijin — public evidence site

**Repo description (paste into GitHub's "Description" field):**

> Public research diary & evidence site for the Lumijin Door-1 trial — one stock rule, measured weekly, verdict after Nov 30, 2027. We don't sell confidence; we publish evidence. Not investment advice.

**Suggested topics (GitHub "Topics" field):**
`quantitative-research` · `trading-research` · `evidence` · `transparency` · `point-in-time` · `backtesting` · `research-trial` · `lumijin`

---

## What lives here

- `index.html` + `assets/` — the Lumijin landing page (static, no build step, no JavaScript frameworks).
- `diary/` — the weekly research diary entries (generated drafts; human-reviewed before publish).
- `CNAME` — the custom domain served by GitHub Pages (one line).

## What deliberately does NOT live here

- No model code, no signals, no live positions or recommendations.
- No research internals: this repository is the **evidence layer only**.

## The trial, in one paragraph

Registered 2026-12-19: one instrument — the top-10 names of the monthly ranking,
equal-long, held one quarter (63 trading days), measured as net excess versus
the S&P 500 after costs. Its pass/fail bar, evaluation set and decision date
were frozen before any new result was read. The verdict is read **once**, on/after
**2027-11-30**, and published regardless of sign. Until then, every weekly
update is monitoring-only.

## Publishing flow

- Weekly: the diary draft is generated from the measurement ledger, reviewed
  for accuracy, then committed here.
- Static hosting: GitHub Pages from the `main` branch root, HTTPS enforced,
  custom domain via `CNAME`.

---

*Lumijin research diary — historical, after costs, not investment advice, full data published. Simulated results are not the same as actual trading.*
