# Plan

| # | Step | Status |
|---|---|---|
| 1 | Adopt the AI Agent Standards | Done |
| 2 | Update the retired GitHub Actions in `hugo.yaml`. `upload-pages-artifact@v1` uses `upload-artifact@v3`, which GitHub stopped accepting on 30 January 2025, so the next deployment is expected to fail | To do |
| 3 | Add a `README.md` (build, run, deploy) and a `LICENSE` | To do |
| 4 | Add pre-commit gates: secret scan, commit message check, site build | To do |
| 5 | Add browser tests for the pages and navigation, with accessibility checks | To do |
