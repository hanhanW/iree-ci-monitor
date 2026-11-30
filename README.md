# iree-ci-monitor

_Updated: 2026-11-30 00:34 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600357) | [5s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600319) | — | 3 |
| `ubuntu-24.04` | github-hosted | 10 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646540083) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600314) | 0% (0/4) | 10 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600288) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600278) | — | 2 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600281) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600384) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600319) | [5s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600319) | [5s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600319) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600285) | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600285) | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600285) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600357) | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600357) | [4s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600357) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600312) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600312) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600312) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600314) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600314) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600314) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600281) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600281) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600281) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600384) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600384) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600384) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600278) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600278) | [3s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600278) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141631563195) | [3s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141631563195) | [3s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141631563195) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600372) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600372) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600372) | 1 |
| `.github/workflows/build_package.yml` | linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600328) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600328) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600328) | 1 |
| `.github/workflows/build_package.yml` | setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646540083) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646540083) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646540083) | 1 |
| `.github/workflows/build_package.yml` | windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600288) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600288) | [2s](https://github.com/iree-org/iree/actions/runs/46358012631/job/141646600288) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158582) | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158582) | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158582) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158822) | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158822) | [2s](https://github.com/iree-org/iree/actions/runs/46352233880/job/141628158822) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/46353843938/job/141633226167) | [1s](https://github.com/iree-org/iree/actions/runs/46353843938/job/141633226167) | [1s](https://github.com/iree-org/iree/actions/runs/46353843938/job/141633226167) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/46357942928/job/141646320028) | [1s](https://github.com/iree-org/iree/actions/runs/46357942928/job/141646320028) | [1s](https://github.com/iree-org/iree/actions/runs/46357942928/job/141646320028) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 91 | 1% (1/91) |  | 2d12h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 76 | 8% (6/76) |  | 2d15h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
