# IkeikeP.github.io

Personal CV website, built with Hugo and hosted by GitHub Pages at <https://franciscobicho.com>.

## Standard

- **Built against:** `ai-standard v6.0.0`
- **Source:** the owner's private `ai-standard` repository. Its address is left out because this repository is public.

If `STANDARD.md` is not in your context, ask the owner for it before doing anything else.

## Project Settings

Defaults are in `STANDARD.md`. List only what differs, each with its ADR (Architecture Decision Record).

| Setting | Value | ADR |
|---|---|---|
| Profile | `prototype` | [0001](docs/decisions/0001-prototype-static-site.md) |
| Project type | `native-web-only` | [0001](docs/decisions/0001-prototype-static-site.md) |
| Default locale | `en-US` | |

## Deviations

Rules from the standard this project changes. Every rule not listed applies as written.

| Section | Deviation | ADR |
|---|---|---|
| Profiles | Stays `prototype` although anyone can open the site. | [0001](docs/decisions/0001-prototype-static-site.md) |
| §4 | The default branch stays `master`: GitHub Pages deploys from it. | [0001](docs/decisions/0001-prototype-static-site.md) |

## Project Notes

- This repository is public. Never commit private addresses, server details or personal data that is not already on the site.
- Text is in `content/`, settings in `hugo.toml`, and the theme in `themes/chringel-hugo-theme/`, which has local changes: do not replace it with the upstream copy.
- A push to `master` runs `.github/workflows/hugo.yaml`, which builds the site with the Hugo version pinned there and publishes it.
- `git push` in the owner's working copy sends to GitHub and to a private mirror. Pulls come from GitHub only, so never commit directly on the mirror.
- Open gaps against the standard are in `docs/plan.md`.
