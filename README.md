# iree-ci-monitor

_Updated: 2026-12-31 23:04 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739121) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739198) | — | 3 |
| `ubuntu-24.04` | github-hosted | 11 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/53092611609/job/164407396084) | [3s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389492163) | 0% (0/4) | 11 |
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739232) | [3s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739063) | — | 2 |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739090) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739115) | — | 2 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739023) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739023) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739023) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739198) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739198) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739198) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739121) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739121) | [4s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739121) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739063) | [3s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739063) | [3s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739063) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389492163) | [3s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389492163) | [3s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389492163) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739087) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739087) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739087) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739117) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739117) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739117) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739089) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739089) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739089) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739084) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739084) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739084) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739232) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739232) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739232) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739090) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739090) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739090) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739115) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739115) | [2s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739115) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389491970) | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389491970) | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164389491970) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164392091290) | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164392091290) | [2s](https://github.com/iree-org/iree/actions/runs/53086965985/job/164392091290) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53092611609/job/164407396084) | [2s](https://github.com/iree-org/iree/actions/runs/53092611609/job/164407396084) | [2s](https://github.com/iree-org/iree/actions/runs/53092611609/job/164407396084) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739105) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739105) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407739105) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407646349) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407646349) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407646349) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407589833) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407589833) | [1s](https://github.com/iree-org/iree/actions/runs/53092668317/job/164407589833) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 125 | 0% (0/125) |  | 1d10h ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 148 | 0% (0/148) |  | 1d10h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
