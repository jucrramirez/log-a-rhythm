# log-a-rhythm

Python project scaffolded from the cookie-monster Copier template (`production` mode).

```mermaid
flowchart LR
  A[src/logarhythm] --> B[tests]
  B --> C[scripts/quality.sh]
  C --> D[CI]

```

## Overview

This repository uses **uv** for environments and dependencies, a `src/logarhythm/` layout, and automated quality and versioning checks. Replace this overview with what the project does and who it is for.

## Features

- `src/logarhythm/` package, tests, `docs/`, pre-commit, and GitHub Actions CI.
- Quality gate: Ruff, mypy, complexipy, import-linter, convention tests, pytest with coverage, pip-audit.
- Version alignment across `pyproject.toml`, `uv.lock`, `CHANGELOG.md`, and `__version__` via `ci/release.sh`.


## Installation

```bash
uv sync --group dev
uv run pre-commit install
```

Requires [uv](https://docs.astral.sh/uv/), Python 3.15+, and the [GitHub CLI (`gh`)](https://cli.github.com/) for the one-time GitHub setup.

Install `gh`:

```bash
# macOS
brew install gh

# Arch Linux
sudo pacman -S github-cli

# Fedora
sudo dnf install gh

# Debian / Ubuntu
sudo apt update && sudo apt install gh
```

## GitHub setup

Dependabot is configured in `.github/dependabot.yml` for `uv` (updates `pyproject.toml` and rebuilds `uv.lock` when needed) and `github-actions`, with pull requests targeting `develop`.

During `copier copy`, `scripts/bootstrap.sh` initializes git on `main` and creates an `Initial commit` when needed. If a GitHub remote or `github_repository` was supplied, it also runs GitHub setup automatically: it starts interactive `gh auth login` when needed, creates a public GitHub repository and pushes `main` when the repository does not exist yet, pushes `main` when the repository exists without `main`, creates `develop`, and protects `main`. It skips with a message if `gh` is missing or unavailable, and skips private repositories (branch protection on GitHub Free requires a public repository). An existing repository with commits is left with changes uncommitted.

Once the repository exists on GitHub and `main` has been pushed, you can also authenticate `gh` and run the setup script manually with the repository URL:

```bash
gh auth login
bash scripts/setup-github.sh https://github.com/OWNER/REPO
```

The script checks that the repository is public, creates `develop` from `main` if needed, and protects `main` with pull requests and the CI `quality` check required.

## Usage

Import and check the package version:

```bash
uv run python -c "import logarhythm as pkg; print(pkg.__version__)"
```



## Running tests

```bash
bash scripts/quality.sh
```

Individual steps: `uv run ruff check .`, `uv run pytest -q`, `uv run pre-commit run --all-files`, `bash ci/release.sh check-consistency`.

## Results

A passing `scripts/quality.sh` run means formatting, linting, types, complexity, imports, conventions, tests (90% coverage on `src/`), dependency audit, pre-commit, and version consistency all succeeded.

## Documentation

- [Contributing](CONTRIBUTING.md) — quality gate, semver, and changelog rules.
- [Changelog](CHANGELOG.md) — release history.
- `docs/` — project documentation (add pages as the project grows).

## Update from template

Copier records the template Git URL in `.copier-answers.yml`. Re-running `copier copy` on a project with that file first asks whether to reuse the existing answers; answering no ignores them and removes the file. From this project root, update with:

```bash
uvx copier update
```

For a fresh recopy:

```bash
uvx copier recopy
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Add a `LICENSE` file and state the license here.
