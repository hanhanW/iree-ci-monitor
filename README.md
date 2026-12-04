# iree-ci-monitor

_Updated: 2026-12-03 23:59 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 1 | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459749) | [5s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459730) | — | 3 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459811) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459768) | — | 2 |
| `ubuntu-24.04` | github-hosted | 9 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459713) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459759) | 0% (0/4) | 9 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459716) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459724) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459730) | [5s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459730) | [5s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459730) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459749) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459749) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459749) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459729) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459729) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459729) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459768) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459768) | [4s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459768) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459759) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459759) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459759) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459811) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459811) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459811) | 1 |
| `.github/workflows/build_package.yml` | setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836325151) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836325151) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836325151) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459716) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459716) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459716) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459724) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459724) | [3s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459724) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813019952) | [3s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813019952) | [3s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813019952) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459726) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459726) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459726) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459713) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459713) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459713) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459695) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459695) | [2s](https://github.com/iree-org/iree/actions/runs/47271925140/job/144836459695) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813020285) | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813020285) | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144813020285) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144816137529) | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144816137529) | [2s](https://github.com/iree-org/iree/actions/runs/47264897347/job/144816137529) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/47271863019/job/144836120867) | [1s](https://github.com/iree-org/iree/actions/runs/47271863019/job/144836120867) | [1s](https://github.com/iree-org/iree/actions/runs/47271863019/job/144836120867) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 55 | 0% (0/55) |  | 1d00h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 46 | 2% (1/46) |  | 1d00h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
