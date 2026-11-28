# iree-ci-monitor

_Updated: 2026-11-28 12:11 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-latest` | github-hosted | 6 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614777) | [3s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652050) | — | 6 |
| `ubuntu-24.04` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46152573487/job/141002175898) | [2s](https://github.com/iree-org/iree/actions/runs/46183962576/job/141099598276) | 0% (0/1) | 3 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `dynamic/pages/pages-build-deployment` | deploy | `ubuntu-latest` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652050) | [3s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652050) | [3s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652050) | 1 |
| `.github/workflows/publish_website.yml` | publish_website | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46152573487/job/141002175898) | [2s](https://github.com/iree-org/iree/actions/runs/46152573487/job/141002175898) | [2s](https://github.com/iree-org/iree/actions/runs/46152573487/job/141002175898) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46183962576/job/141099598276) | [2s](https://github.com/iree-org/iree/actions/runs/46183962576/job/141099598276) | [2s](https://github.com/iree-org/iree/actions/runs/46183962576/job/141099598276) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (actions) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614777) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614777) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614777) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (javascript) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003615009) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003615009) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003615009) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (python) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614989) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614989) | [2s](https://github.com/iree-org/iree/actions/runs/46153043901/job/141003614989) | 1 |
| `dynamic/pages/pages-build-deployment` | build | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003612926) | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003612926) | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003612926) | 1 |
| `dynamic/pages/pages-build-deployment` | report-build-status | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652036) | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652036) | [2s](https://github.com/iree-org/iree/actions/runs/46153043385/job/141003652036) | 1 |
| `.github/workflows/build_package.yml` | Trigger validate and publish release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/46110824722/job/140951402046) | [1s](https://github.com/iree-org/iree/actions/runs/46110824722/job/140951402046) | [1s](https://github.com/iree-org/iree/actions/runs/46110824722/job/140951402046) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 91 | 1% (1/91) |  | 23h48m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 76 | 8% (6/76) |  | 1d03h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
