# iree-ci-monitor

_Updated: 2026-12-20 04:28 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284859) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284909) | — | 3 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284841) | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284855) | — | 2 |
| `ubuntu-24.04` | github-hosted | 11 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284822) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161990853) | 0% (0/1) | 11 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284860) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284872) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284859) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284859) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284859) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284853) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284853) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284853) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284909) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284909) | [4s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284909) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284841) | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284841) | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284841) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284855) | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284855) | [3s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284855) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284856) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284856) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284856) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284822) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284822) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284822) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284890) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284890) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284890) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284867) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284867) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284867) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084212687) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084212687) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084212687) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284860) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284860) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284860) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284872) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284872) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284872) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084163627) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084163627) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084163627) | 1 |
| `.github/workflows/candidate_release.yml` | Update latest-snapshot branch | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161990853) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161990853) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161990853) | 1 |
| `.github/workflows/candidate_release.yml` | Validate / Validate packages | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161232612) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161232612) | [2s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161232612) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50584292197/job/156084026020) | [2s](https://github.com/iree-org/iree/actions/runs/50584292197/job/156084026020) | [2s](https://github.com/iree-org/iree/actions/runs/50584292197/job/156084026020) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284898) | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284898) | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156084284898) | 1 |
| `.github/workflows/candidate_release.yml` | Release / Create release | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161479875) | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161479875) | [1s](https://github.com/iree-org/iree/actions/runs/50584335703/job/156161479875) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 469 | 0% (1/469) |  | 1d14h ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 380 | 0% (0/380) |  | 1d15h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
