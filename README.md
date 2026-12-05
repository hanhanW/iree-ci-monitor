# iree-ci-monitor

_Updated: 2026-12-04 23:56 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 1 | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219002) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219014) | — | 3 |
| `ubuntu-24.04` | github-hosted | 6 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219022) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219218) | 0% (0/1) | 6 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218988) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218970) | — | 2 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219004) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219010) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219014) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219014) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219014) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219002) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219002) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219002) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218963) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218963) | [4s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218963) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218985) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218985) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218985) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219218) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219218) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219218) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218970) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218970) | [3s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218970) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219022) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219022) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219022) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219023) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219023) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219023) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218988) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218988) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556218988) | 1 |
| `.github/workflows/build_package.yml` | setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556160252) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556160252) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556160252) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219010) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219010) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219010) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219004) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219004) | [2s](https://github.com/iree-org/iree/actions/runs/47482400682/job/145556219004) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/47482345384/job/145555972742) | [1s](https://github.com/iree-org/iree/actions/runs/47482345384/job/145555972742) | [1s](https://github.com/iree-org/iree/actions/runs/47482345384/job/145555972742) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 19 | 0% (0/19) |  | 2d00h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 14 | 0% (0/14) |  | 2d00h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
