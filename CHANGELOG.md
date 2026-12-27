# Changelog

## Unreleased

- `python-cli.yml`: `min_python` has no default any more; without it the tests run once, on `prod_python`. `secrets: true` runs gitleaks only, and the `trufflehog_exclude` input is gone from this workflow (`secrets.yml` keeps both scanners and the input). `scripts/command-inventory.py` is no longer called.
- `python-cli.yml`: one job instead of five. The tests on both Pythons, the lint, the audit and the smoke run at the same time, each with its own log group, and any failure fails the job. A push to a private repo is billed 2 minutes instead of 6. Job names changed.
- `go-cli.yml`: keeps the Go build cache.
- `python-cli.yml`: the audit lets GHSA-rr9w-vmjp-9cg9 (Pillow, no fixed release) through until 2027-02-01, and fails before that once a fix version is published, on any other advisory, or when the repo's Python files name `ImageMath`.
- `secrets.yml`: optional `trufflehog_exclude` input (regexes of paths TruffleHog skips). `python-cli.yml`: library mode (`library`, `module`) that replaces the install-and-smoke steps with a fresh install and an import; apt steps retry the mirror and time out after 5 minutes.
- First version: `secrets.yml` (gitleaks and trufflehog over the full history, offline containers pinned by digest), `python-cli.yml` (tests on the oldest and production Python, ruff syntax lint, pip-audit of the locked runtime dependencies, fresh-install smoke with the network cut and a guard against local `uv` path sources) and `go-cli.yml` (vet and test, govulncheck, build and smoke).
