# iree-ci-monitor

_Updated: 2026-12-25 22:02 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [9s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230373) | [10s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230309) | — | 2 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230320) | [5s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230316) | — | 3 |
| `ubuntu-24.04` | github-hosted | 11 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464078640) | [3s](https://github.com/iree-org/iree/actions/runs/51900895164/job/160463862496) | 0% (0/3) | 10 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230322) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230311) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [10s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230309) | [10s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230309) | [10s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230309) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [9s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230373) | [9s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230373) | [9s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230373) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230316) | [5s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230316) | [5s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230316) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230320) | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230320) | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230320) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230319) | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230319) | [4s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230319) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/51900895164/job/160463862496) | [3s](https://github.com/iree-org/iree/actions/runs/51900895164/job/160463862496) | [3s](https://github.com/iree-org/iree/actions/runs/51900895164/job/160463862496) | 1 |
| `.github/workflows/issue_greeter.yml` | issue-greeter | `ubuntu-24.04` | 2 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51899261659/job/160458626575) | [2s](https://github.com/iree-org/iree/actions/runs/51899258183/job/160458615803) | [2s](https://github.com/iree-org/iree/actions/runs/51899258183/job/160458615803) | 2 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230289) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230289) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230289) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230268) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230268) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230268) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230295) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230295) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230295) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230381) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230381) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230381) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230311) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230311) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230311) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464078640) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464078640) | [2s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464078640) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230354) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230354) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230354) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464158517) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464158517) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464158517) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230322) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230322) | [1s](https://github.com/iree-org/iree/actions/runs/51900960530/job/160464230322) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | 0s | 0s | 0s | 0 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 275 | 0% (0/275) |  | 17h00m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 318 | 0% (0/318) |  | 17h00m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
