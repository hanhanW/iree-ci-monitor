# iree-ci-monitor

_Updated: 2026-12-18 21:22 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857772) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857779) | — | 3 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857761) | [3s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857712) | — | 2 |
| `ubuntu-24.04` | github-hosted | 29 | 0 | — | — | 3 | [2s](https://github.com/iree-org/iree/actions/runs/50338559388/job/155436067207) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857789) | 0% (0/3) | 28 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857811) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857757) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857779) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857779) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857779) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857739) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857739) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857739) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857772) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857772) | [4s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857772) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857712) | [3s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857712) | [3s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857712) | 1 |
| `.github/workflows/pkgci.yml` | pkgci_summary / summary | `ubuntu-24.04` | 18 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50325599028/job/155463784404) | [2s](https://github.com/iree-org/iree/actions/runs/50347752194/job/155495988715) | [3s](https://github.com/iree-org/iree/actions/runs/50335414119/job/155450232918) | 18 |
| `.github/workflows/ci.yml` | ci_summary / summary | `ubuntu-24.04` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50335407567/job/155416454644) | [2s](https://github.com/iree-org/iree/actions/runs/50338559410/job/155508142273) | [2s](https://github.com/iree-org/iree/actions/runs/50338559410/job/155508142273) | 2 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857733) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857733) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857733) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857695) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857695) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857695) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857762) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857762) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857762) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857789) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857789) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857789) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857761) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857761) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857761) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857757) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857757) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857757) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656724752) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656724752) | [2s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656724752) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50447073204/job/155656476456) | [2s](https://github.com/iree-org/iree/actions/runs/50447073204/job/155656476456) | [2s](https://github.com/iree-org/iree/actions/runs/50447073204/job/155656476456) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857734) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857734) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857734) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656782397) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656782397) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656782397) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857811) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857811) | [1s](https://github.com/iree-org/iree/actions/runs/50447150055/job/155656857811) | 1 |
| `.github/workflows/issue_greeter.yml` | issue-greeter | `ubuntu-24.04` | 1 | 0 | — | — | 0s | 0s | 0s | 0 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 481 | 0% (1/481) |  | 7h11m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 390 | 0% (0/390) |  | 8h13m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
