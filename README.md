# ci-workflows

Reusable GitHub Actions workflows for small command-line tool repos, so each repo calls one shared piece instead of carrying its own copy. [MIT licensed](LICENSE).

| Workflow | Does |
|----------|------|
| `secrets.yml` | gitleaks and trufflehog over the full git history, in offline containers pinned by digest |
| `python-cli.yml` | tests on the production Python and, when named, the oldest one, ruff syntax lint, pip-audit of the locked runtime dependencies, fresh-install smoke with the network cut |
| `go-cli.yml` | vet and test, govulncheck, build and smoke |

Everything third-party is pinned by SHA or digest. Callers need only `contents: read`.

## Python tool

Expects `pyproject.toml` and `uv.lock`. Runs `uv sync --locked` and `uv run --locked pytest`.

```yaml
name: ci
on:
  push:
  pull_request:
  schedule:
    - cron: "17 5 * * 1"   # weekly: only audit and smoke run
permissions:
  contents: read
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  secrets:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/secrets.yml@v1
  python:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/python-cli.yml@v1
    with:
      command: mytool
      min_python: "3.12"
```

| Input | Default | Meaning |
|-------|---------|---------|
| `command` | `""` | installed command, used by the default smoke line |
| `apt` | `""` | space-separated apt packages installed before tests and smoke |
| `prod_python` | `3.14.7` | Python used in production: tests, audit, smoke |
| `min_python` | `""` | oldest supported Python: tested as well when set |
| `secrets` | `false` | also run gitleaks over the full history in this job, in place of the `secrets.yml` job |
| `smoke` | `"$CMD" --help` | shell lines run after a fresh install, with the network cut |
| `library` | `false` | no executable: the smoke check installs the repo fresh into a clean venv on `prod_python` and imports `module` instead of running `smoke` |
| `module` | `""` | module imported in library mode (required there) |

The smoke check installs the tool like a consumer would, from the checked-out commit without `uv.lock` (`uv tool install "git+file://$PWD@$GITHUB_SHA"`), then runs the lines under `sudo unshare -n`, which leaves the process with no network interface; it fails first if a request still gets out. A guard also fails it when `pyproject.toml` or a PEP 723 script header has a `[tool.uv.sources]` entry with a `path`.

apt installs retry the mirror three times and give up after 5 minutes; if that fails, the package lists are refreshed and the install is tried once more.

pip-audit skips requirements that are git URLs; those are not audited.

One advisory with no fixed release, GHSA-rr9w-vmjp-9cg9 (Pillow), does not fail the audit until 2027-02-01, unless the repo names `ImageMath`; it fails again as soon as a fix version is published.

## Go tool

```yaml
name: ci
on: [push, pull_request]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  secrets:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/secrets.yml@v1
  go:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/go-cli.yml@v1
    with:
      build: go build -trimpath -o "$BIN" ./cmd/mytool
```

| Input | Default | Meaning |
|-------|---------|---------|
| `check` | `make vet test` | vet and test line |
| `build` | `go build -trimpath -o "$BIN" .` | must write the binary to `$BIN` |
| `smoke` | `"$BIN" --help` | run on the built binary |
| `vuln` | `govulncheck ./...` | vulnerability scan; govulncheck is installed at a pinned version |

The Go version comes from `go.mod`. A tool that needs build flags or environment variables (tags, `GOEXPERIMENT`, cgo) sets them in its `check`, `build` and `vuln` lines.

## Secrets only

```yaml
name: ci
on: [push, pull_request]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  secrets:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/secrets.yml@v1
```

`secrets.yml` takes an optional `trufflehog_exclude`: newline-separated regexes of repo paths TruffleHog skips, for committed third-party files that hold vendor keys (for example a saved public web bundle). It does not change the gitleaks step.

```yaml
  secrets:
    uses: mihailmariusiondev/ci-workflows/.github/workflows/secrets.yml@v1
    with:
      trufflehog_exclude: |
        ^evidence/bundles/
```

## zizmor in callers

zizmor flags `uses:` refs that are not a full SHA. Callers pin these workflows by tag on purpose; allow it in `.github/zizmor.yml`:

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        mihailmariusiondev/*: ref-pin
```
