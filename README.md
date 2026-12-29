<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-dev2-pr: Track dev2 teammate PRs via CLI, JSON, and TUI">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

`cubrid-dev2-pr` tracks open pull requests in `CUBRID/cubrid` from the dev2 teammate set, showing approval progress, direct review-request state, your own latest review state, opened date, and a drill-down detail view. It delegates GitHub queries and authentication to the GitHub CLI (`gh`).

On a fresh machine (Rocky 8, RHEL, Ubuntu, or macOS), see [docs/INSTALL.md](docs/INSTALL.md). An extended Korean usage guide lives at [docs/USAGE.ko.md](docs/USAGE.ko.md).

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Workflow diagram of cubrid-dev2-pr loading TOML config, calling gh pr list, scoring approvals, and rendering table, JSON, or Textual TUI">
  </picture>
</p>

`cubrid-dev2-pr` loads `~/.config/cubrid-dev2-pr/config.toml` (auto-seeding it on first run), applies CLI flag overrides, and checks that `gh` is installed and authenticated (exiting with code `1` on bad TOML or auth failure). It fetches open PRs with `gh pr list` using server-side `created:>=` and `--limit` filters, filters to configured teammates and optional draft or `--requested-only` criteria, and calculates latest-review pool counts. Results render as a Rich table, a `--json` array, or an interactive Textual TUI that fetches each PR body lazily on Enter.

## Quickstart

Requires [`uv`](https://docs.astral.sh/uv/) (which provides Python 3.11+ automatically) and [`gh`](https://cli.github.com/) authenticated via `gh auth status`.

```sh
# from a local clone
uv tool install .

# or straight from GitHub
uv tool install git+https://github.com/vimkim/cubrid-dev2-pr.git
```

## Preview

![cubrid-dev2-pr listing open CUBRID teammate PRs as a color-coded table, with approval ratios and per-reviewer state](./docs/images/screenshot.svg)

## Usage and configuration

```sh
cubrid-dev2-pr                      # open teammate PRs as a colored table
cubrid-dev2-pr --drafts             # include draft PRs
cubrid-dev2-pr --repo CUBRID/cubrid
cubrid-dev2-pr --reviewer vimkim
cubrid-dev2-pr --limit 300
cubrid-dev2-pr --since-months 6     # only PRs opened in the last 6 months
cubrid-dev2-pr --since-months 0     # no time bound (all open PRs)
cubrid-dev2-pr --requested-only     # only direct requests to the configured reviewer
cubrid-dev2-pr --json               # stable machine-readable rows
cubrid-dev2-pr --json --requested-only
cubrid-dev2-pr --tui                # interactive Textual UI
```

`--requested-only` composes with table, TUI, and JSON modes. `--json` emits an array containing PR identity and display fields, approval counts, direct request state, and the configured reviewer's latest review state. `--json` and `--tui` are mutually exclusive.

In the TUI: Up/Down move the row cursor, Enter opens the PR detail view (fetching and rendering the Markdown body on demand), Esc returns to the list, and `q` or Ctrl-C quits.

### Approval semantics

- **APPROVALS** (`approved / pool`): only each reviewer's latest review counts. The numerator counts distinct reviewers whose latest state is `APPROVED`; the denominator is the deduplicated union of latest-review authors and outstanding requested reviewers (bots and non-teammates included). For example, 3 approvers plus 6 other reviewers or requested reviewers yields `3/9`. A reviewer who approved and later requested changes is not counted as approved.
- **MY REVIEW**: shows the configured reviewer's latest state as `APPROVED`, `CHANGES_REQUESTED`, `commented only`, `not reviewed`, or `self-authored`. Change the tracked login with `--reviewer` or `reviewer` in config.
- **REQUESTED**: shows `yes` only when the PR has an outstanding direct user review request for the configured reviewer. Team requests do not count.

### Configuration

First run creates `~/.config/cubrid-dev2-pr/config.toml` (honoring `$XDG_CONFIG_HOME`), seeded with the dev2 teammate logins. CLI flags override these defaults:

```toml
teammates    = ["hgryoo", "hornetmj", "hyahong", "vimkim", "..."]
reviewer     = "vimkim"       # change to your own login
repo         = "CUBRID/cubrid"
limit        = 300            # max PRs fetched by `gh pr list`
since_months = 3             # only PRs opened in the last N months; 0 = no bound
```

`limit` and `since_months` run server-side through `gh` (`--limit` and `created:>=<cutoff> sort:created-desc`), so the date window narrows the set before `--limit` truncates it and keeps the newest PRs first.

## Development and license

```sh
uv sync          # create .venv, install runtime + dev deps
just check       # lint + format check + mypy (strict) + pytest
just run         # run the CLI from the local venv
just --choose    # pick a recipe interactively
just --list      # list all recipes
```

Without `just`, run `uv run ruff check`, `uv run ruff format`, `uv run mypy`, `uv run pytest`, and `uv run cubrid-dev2-pr`. Regenerate the Rich terminal capture with `just screenshot` (or `just screenshot 12` to cap rows). See [PLAN.md](PLAN.md) for the design notes.

Diagram source lives in `assets/readme/source/how-it-works.json`; regenerate the theme-aware SVGs with Archify (`finalize` + `export-svg.mjs`).

`pyproject.toml` declares the MIT license; there is no standalone `LICENSE` file in this repository.
