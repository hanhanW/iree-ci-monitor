# iree-ci-monitor

_Updated: 2026-12-30 22:35 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | — | 2 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | — | 3 |
| `ubuntu-24.04` | github-hosted | 12 | 0 | — | — | 2 | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | 0% (0/4) | 12 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 142 | 0% (0/142) |  | 10h16m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 164 | 0% (0/164) |  | 10h18m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
