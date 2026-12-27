---
DATE: 2026-07-15
STATUS: CANONICAL
---

# PH-GH-Component-IO — Tech Stack

## Runtime

- **IronPython 2.7** (Rhino's GHPython interpreter). Every module carries `# -*- Python Version: 2.7 -*-`. Declared `requires-python = ">=3.10"` covers the CPython tooling/typing side, but the shipping code must stay IPy2.7-safe.

## Dependencies

- **Runtime: none** (`dependencies = []`). It wraps Rhino/GH APIs that exist only at runtime; `ladybug_rhino` and similar are imported defensively where needed.
- Dev extras: `black`, `isort`, `Grasshopper-stubs`, `Rhino-stubs` (stubs for static checking against the GH/Rhino API).

## Packaging & distribution

- `pyproject.toml` has real `[project]` metadata (name `PH-GH-Component-IO`, GPL-3.0), single package `ph_gh_component_io`.
- **Distributed via GitHub, not PyPI.** Installed onto the Rhino Python path by the plugin installers / vendored by consumers.

## Versioning

- **`main` requires CI and allows auto-merge.** The ruleset *main: CI must pass* requires the PR checks, so a PR can arm auto-merge and GitHub merges it once they pass. Repository admins (direct planning pushes) and the deploy key *Release bump (CI)* bypass it. The release job in `.github/workflows/ci.yml` pushes with that key (secret `RELEASE_DEPLOY_KEY`), because GitHub Actions' own token cannot bypass a repository ruleset. The key is written to disk only inside the push step; checkout keeps no credentials, so the dependencies, builds and tests in the same job never see it. Version commits carry `[skip ci]` (`message` under `[tool.bumpversion]`), and the job checks the marker before it pushes. An empty secret, a removed or read-only key, or a missing bypass all fail the release at the push step, before anything is published: fix the key or the ruleset, then run the workflow again.
- A push to `main` releases a version if anything outside `planning/`, `context/`, `docs/`, `.github/`, markdown and `.gitignore` changed since the latest release tag, whichever push brought it. A push that lands during a release makes that release's version push fail; the run of the later push then releases both changes, even if that push holds only docs. A run releases only code that it tested: if newer shippable code is on `main` when it reaches the release job, it releases nothing, and the run of the newer commit releases both changes. This holds for a manual run too, and the job's queue keeps every waiting run (`queue: max`). If the checks of the newer commit fail, nothing is released until a later push fixes them. If the newer commit has no run (`[skip ci]` in its message), run the CI workflow by hand on `main`.
- The version goes up by a patch, unless a pull request merged since the latest tag has the label `bump:minor` or `bump:major`; the highest label counts, for a manual run too. A label therefore still counts if a later run releases the change.
- `.github/tests/test_release_job.py` tests this decision and runs in the `Tests` job. It is not under `tests/`, because a change there releases a version. The release job and this test are the same in honeybee_REVIVE, PH_units, honeybee_ref, PH_ADORB and PH_GH_Component_IO: change all five together.
- `bump-my-version` updates the version in `pyproject.toml` and tags `v{version}`. **No publish step** — tag only.

## CI

- `.github/workflows/ci.yml` runs on push/PR to main: `python -m pytest tests/ || echo "No tests found — skipping"` (tests are a no-op until a `tests/` dir exists), then the test of the release decision, then auto bump-and-tag + GitHub Release.

## Formatting

- **Black**, line length 120 (no ruff configured here).

## Docs

- No `docs/` folder / docs-hub spoke in this repo.
