# iree-ci-monitor

_Updated: 2026-12-26 21:53 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484259) | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484290) | — | 3 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484286) | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484243) | — | 2 |
| `ubuntu-24.04` | github-hosted | 8 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484255) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484283) | 0% (0/1) | 8 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484288) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484304) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484259) | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484259) | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484259) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484290) | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484290) | [5s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484290) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484296) | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484296) | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484296) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484243) | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484243) | [4s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484243) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484236) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484236) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484236) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484283) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484283) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484283) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484244) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484244) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484244) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484286) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484286) | [3s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484286) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484255) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484255) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484255) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484230) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484230) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484230) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973401054) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973401054) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973401054) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484304) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484304) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484304) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484288) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484288) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973484288) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973348490) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973348490) | [2s](https://github.com/iree-org/iree/actions/runs/52060869118/job/160973348490) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52060800303/job/160973125614) | [2s](https://github.com/iree-org/iree/actions/runs/52060800303/job/160973125614) | [2s](https://github.com/iree-org/iree/actions/runs/52060800303/job/160973125614) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 275 | 0% (0/275) |  | 1d16h ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 318 | 0% (0/318) |  | 1d16h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
