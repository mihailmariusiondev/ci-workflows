# Changelog

## Unreleased

- `secrets.yml`: optional `trufflehog_exclude` input (regexes of paths TruffleHog skips). `python-cli.yml`: library mode (`library`, `module`) that replaces the install-and-smoke steps with a fresh install and an import; apt steps retry the mirror and time out after 5 minutes.
- First version: `secrets.yml` (gitleaks and trufflehog over the full history, offline containers pinned by digest), `python-cli.yml` (tests on the oldest and production Python, ruff syntax lint, pip-audit of the locked runtime dependencies, fresh-install smoke with the network cut and a guard against local `uv` path sources) and `go-cli.yml` (vet and test, govulncheck, build and smoke).
