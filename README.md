# iree-ci-monitor

_Updated: 2026-12-05 23:42 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04` | github-hosted | 6 | 0 | — | — | 2 | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698087) | [8s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698068) | 0% (0/1) | 6 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698089) | [5s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698073) | — | 3 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698062) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698063) | — | 2 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698128) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698093) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698068) | [8s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698068) | [8s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698068) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698073) | [5s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698073) | [5s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698073) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698089) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698089) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698089) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698082) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698082) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698082) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698139) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698139) | [4s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698139) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698132) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698132) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698132) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698087) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698087) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698087) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698062) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698062) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698062) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698063) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698063) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698063) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698093) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698093) | [3s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698093) | 1 |
| `.github/workflows/build_package.yml` | setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962611143) | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962611143) | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962611143) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698128) | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698128) | [2s](https://github.com/iree-org/iree/actions/runs/47611696525/job/145962698128) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47611640356/job/145962429501) | [2s](https://github.com/iree-org/iree/actions/runs/47611640356/job/145962429501) | [2s](https://github.com/iree-org/iree/actions/runs/47611640356/job/145962429501) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 25 | 0% (0/25) |  | 13h02m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 19 | 0% (0/19) |  | 13h05m ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
