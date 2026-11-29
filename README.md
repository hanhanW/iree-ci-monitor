# iree-ci-monitor

_Updated: 2026-11-28 23:35 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107259) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107273) | — | 3 |
| `ubuntu-24.04` | github-hosted | 6 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107217) | [3s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107253) | 0% (0/1) | 6 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107235) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107256) | — | 2 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107263) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107300) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107244) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107244) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107244) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107259) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107259) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107259) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107273) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107273) | [4s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107273) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107253) | [3s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107253) | [3s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107253) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107217) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107217) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107217) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107241) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107241) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107241) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107228) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107228) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107228) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107256) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107256) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107256) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107235) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107235) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107235) | 1 |
| `.github/workflows/build_package.yml` | setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237063668) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237063668) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237063668) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107263) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107263) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107263) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107300) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107300) | [2s](https://github.com/iree-org/iree/actions/runs/46227927435/job/141237107300) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46227882748/job/141236919755) | [2s](https://github.com/iree-org/iree/actions/runs/46227882748/job/141236919755) | [2s](https://github.com/iree-org/iree/actions/runs/46227882748/job/141236919755) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 91 | 1% (1/91) |  | 1d11h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 76 | 8% (6/76) |  | 1d15h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
