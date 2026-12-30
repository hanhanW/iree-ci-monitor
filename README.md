# iree-ci-monitor

_Updated: 2026-12-29 22:40 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [6s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554779) | [19s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554807) | — | 2 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 1 | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554782) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554811) | — | 3 |
| `ubuntu-24.04` | github-hosted | 11 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554758) | [3s](https://github.com/iree-org/iree/actions/runs/52684408405/job/163045981224) | 0% (0/4) | 11 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554820) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554844) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [19s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554807) | [19s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554807) | [19s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554807) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554779) | [6s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554779) | [6s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554779) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554811) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554811) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554811) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554781) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554781) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554781) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554782) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554782) | [4s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554782) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389542) | [3s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389542) | [3s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389542) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52684408405/job/163045981224) | [3s](https://github.com/iree-org/iree/actions/runs/52684408405/job/163045981224) | [3s](https://github.com/iree-org/iree/actions/runs/52684408405/job/163045981224) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554806) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554806) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554806) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554815) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554815) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554815) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554857) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554857) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554857) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554758) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554758) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554758) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554820) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554820) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554820) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554844) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554844) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554844) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046374378) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046374378) | [2s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046374378) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389257) | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389257) | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163022389257) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163025966521) | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163025966521) | [2s](https://github.com/iree-org/iree/actions/runs/52677224018/job/163025966521) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554841) | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554841) | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046554841) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046480890) | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046480890) | [1s](https://github.com/iree-org/iree/actions/runs/52684522798/job/163046480890) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 131 | 0% (0/131) |  | 11h31m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 153 | 0% (0/153) |  | 11h36m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
