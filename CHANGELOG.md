# Changelog

## Unreleased

- First version: `secrets.yml` (gitleaks and trufflehog over the full history, offline containers pinned by digest), `python-cli.yml` (tests on the oldest and production Python, ruff syntax lint, pip-audit of the locked runtime dependencies, fresh-install smoke with the network cut and a guard against local `uv` path sources) and `go-cli.yml` (vet and test, govulncheck, build and smoke).
