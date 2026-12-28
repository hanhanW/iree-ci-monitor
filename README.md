# iree-ci-monitor

_Updated: 2026-12-27 22:48 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991571) | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991619) | — | 2 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991565) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991579) | — | 3 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991618) | [3s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991667) | — | 2 |
| `ubuntu-24.04` | github-hosted | 12 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991544) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991626) | 0% (0/5) | 12 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991571) | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991571) | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991571) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991619) | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991619) | [5s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991619) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991579) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991579) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991579) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991565) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991565) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991565) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991494) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991494) | [4s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991494) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991667) | [3s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991667) | [3s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991667) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991563) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991563) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991563) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991544) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991544) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991544) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991626) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991626) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991626) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991574) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991574) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991574) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991577) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991577) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991577) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513912001) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513912001) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513912001) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991618) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991618) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513991618) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513844604) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513844604) | [2s](https://github.com/iree-org/iree/actions/runs/52229502394/job/161513844604) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492387054) | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492387054) | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492387054) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161496824315) | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161496824315) | [2s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161496824315) | 1 |
| `.github/workflows/scorecard.yml` | Scorecard analysis | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52241345033/job/161551298560) | [2s](https://github.com/iree-org/iree/actions/runs/52241345033/job/161551298560) | [2s](https://github.com/iree-org/iree/actions/runs/52241345033/job/161551298560) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492386540) | [1s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492386540) | [1s](https://github.com/iree-org/iree/actions/runs/52222785530/job/161492386540) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52229431357/job/161513618909) | [1s](https://github.com/iree-org/iree/actions/runs/52229431357/job/161513618909) | [1s](https://github.com/iree-org/iree/actions/runs/52229431357/job/161513618909) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 285 | 0% (0/285) |  | 17h58m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 330 | 0% (0/330) |  | 17h58m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
