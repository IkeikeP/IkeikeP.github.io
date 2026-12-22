# 0001 — Treat the site as a prototype

- **Status:** `Accepted`
- **Date:** 2026-12-22

## Context

This is a one-person CV website: static pages, with no login, forms, database or server of our own. GitHub hosts it for free. The standard makes a project `production` once anyone can open it, which would require work such as restore drills, runbooks and a threat model.

## Options Considered

| Option | Summary | Upside | Downside |
|---|---|---|---|
| A | `prototype`, deploying from `master` | Little upkeep; the deployment is unchanged | Departs from two rules of the standard |
| B | `production`, deploying from `main` | Follows the standard as written | Much paperwork for a few static pages |
| C | Do not adopt the standard | No work | No shared rules for agents |

## Decision

> **We chose `prototype` on `master` instead of `production` on `main`.**

## Rationale

The site stores nothing and runs nothing of ours, so the risk is close to zero. The worst likely failure is a wrong or missing page, fixed by a new push. Renaming the branch could break the deployment and brings no benefit here.

## Consequences

**Positive:** changes stay quick, and agents still follow the rules on secrets, commits and testing.

**Negative / accepted costs:** the site is public without the full set of production checks.

**Follow-up required:** the open steps in [the plan](../plan.md).

## Rejected Alternatives

| Option | Why rejected | Reconsider if |
|---|---|---|
| B | The cost is far above the risk | The site gets a login, a form, analytics, payments or a backend |
| C | The owner wants the same rules everywhere | The rules get in the way of small edits |
