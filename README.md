# iree-ci-monitor

_Updated: 2026-12-20 21:48 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859392) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859396) | — | 3 |
| `ubuntu-24.04` | github-hosted | 11 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551752278) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859445) | 0% (0/4) | 11 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859504) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859474) | — | 2 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859343) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859540) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859396) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859396) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859396) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859384) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859384) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859384) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859392) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859392) | [5s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859392) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859367) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859367) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859367) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859445) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859445) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859445) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859388) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859388) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859388) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859474) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859474) | [3s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859474) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859354) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859354) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859354) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859431) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859431) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859431) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859504) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859504) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859504) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551752278) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551752278) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551752278) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859540) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859540) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859540) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859343) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859343) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551859343) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551651033) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551651033) | [2s](https://github.com/iree-org/iree/actions/runs/50733210866/job/156551651033) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530898227) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530898227) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530898227) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530897918) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530897918) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156530897918) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156535285571) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156535285571) | [2s](https://github.com/iree-org/iree/actions/runs/50726639914/job/156535285571) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50733118355/job/156551371725) | [2s](https://github.com/iree-org/iree/actions/runs/50733118355/job/156551371725) | [2s](https://github.com/iree-org/iree/actions/runs/50733118355/job/156551371725) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 457 | 0% (1/457) |  | 2d07h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 370 | 0% (0/370) |  | 2d08h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
