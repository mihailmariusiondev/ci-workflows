# ci-workflows
Reusable GitHub Actions workflows for own tool repos: secret scans, Python CLI checks, Go CLI checks. Callers pin a tag: public repos `@v1`, private ones `@v3`.

## Commands
| Task | Command |
|------|---------|
| Lint workflows | `actionlint` |
| Audit workflows | `uvx zizmor@1.33.1 --offline .` |

## Runtime
- Workflows only, no code. Every third-party action is pinned by commit SHA and every container image by digest, with the version in a comment.
- `permissions: contents: read` and `persist-credentials: false` everywhere.

## Gotchas
- Public repo: nothing personal in workflows, docs or commits.
- Callers' event decides the jobs: on `schedule`, `python-cli.yml` runs only `audit` and `smoke`.
- Changing an input or a job name breaks callers on `@v1`: add inputs with defaults, or publish a new tag; a published tag does not move (forced pushes are blocked).
- `.github/zizmor.yml` allows ref-pins for `mihailmariusiondev/*`; callers copy it.
