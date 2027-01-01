# iree-ci-monitor

_Updated: 2027-01-01 11:56 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-latest` | github-hosted | 6 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020744) | [3s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072321) | — | 6 |
| `ubuntu-24.04` | github-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/53148843918/job/164583173981) | [2s](https://github.com/iree-org/iree/actions/runs/53172161187/job/164656570639) | 0% (0/1) | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `dynamic/pages/pages-build-deployment` | deploy | `ubuntu-latest` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072321) | [3s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072321) | [3s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072321) | 1 |
| `.github/workflows/publish_website.yml` | publish_website | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53148843918/job/164583173981) | [2s](https://github.com/iree-org/iree/actions/runs/53148843918/job/164583173981) | [2s](https://github.com/iree-org/iree/actions/runs/53148843918/job/164583173981) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53172161187/job/164656570639) | [2s](https://github.com/iree-org/iree/actions/runs/53172161187/job/164656570639) | [2s](https://github.com/iree-org/iree/actions/runs/53172161187/job/164656570639) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (actions) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020980) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020980) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020980) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (javascript) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020744) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020744) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020744) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (python) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020946) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020946) | [2s](https://github.com/iree-org/iree/actions/runs/53149430098/job/164585020946) | 1 |
| `dynamic/pages/pages-build-deployment` | build | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585015826) | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585015826) | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585015826) | 1 |
| `dynamic/pages/pages-build-deployment` | report-build-status | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072438) | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072438) | [2s](https://github.com/iree-org/iree/actions/runs/53149428891/job/164585072438) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 125 | 0% (0/125) |  | 1d23h ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 148 | 0% (0/148) |  | 1d23h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
