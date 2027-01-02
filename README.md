# iree-ci-monitor

_Updated: 2027-01-02 10:29 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `ubuntu-latest` | github-hosted | 6 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165088962911) | [13s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027777) | — | 6 |
| `ubuntu-24.04` | github-hosted | 12 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121367157) | [3s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164989161725) | 0% (0/1) | 10 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `dynamic/pages/pages-build-deployment` | deploy | `ubuntu-latest` | 1 | 0 | — | — | [13s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027777) | [13s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027777) | [13s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027777) | 1 |
| `.github/workflows/candidate_release.yml` | Update latest-snapshot branch | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164989161725) | [3s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164989161725) | [3s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164989161725) | 1 |
| `.github/workflows/candidate_release.yml` | Release / Create release | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988456703) | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988456703) | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988456703) | 1 |
| `.github/workflows/candidate_release.yml` | Validate / Validate packages | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988188471) | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988188471) | [2s](https://github.com/iree-org/iree/actions/runs/53252251122/job/164988188471) | 1 |
| `.github/workflows/ci.yml` | ci_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121367157) | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121367157) | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121367157) | 1 |
| `.github/workflows/ci.yml` | setup / setup | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121289400) | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121289400) | [2s](https://github.com/iree-org/iree/actions/runs/53291272093/job/165121289400) | 1 |
| `.github/workflows/lint.yml` | pre-commit | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272073/job/165121283267) | [2s](https://github.com/iree-org/iree/actions/runs/53291272073/job/165121283267) | [2s](https://github.com/iree-org/iree/actions/runs/53291272073/job/165121283267) | 1 |
| `.github/workflows/pkgci.yml` | pkgci_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121376090) | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121376090) | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121376090) | 1 |
| `.github/workflows/pkgci.yml` | setup / setup | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121290096) | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121290096) | [2s](https://github.com/iree-org/iree/actions/runs/53291272157/job/165121290096) | 1 |
| `.github/workflows/publish_website.yml` | publish_website | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53307566356/job/165087166260) | [2s](https://github.com/iree-org/iree/actions/runs/53307566356/job/165087166260) | [2s](https://github.com/iree-org/iree/actions/runs/53307566356/job/165087166260) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53291272109/job/165036030272) | [2s](https://github.com/iree-org/iree/actions/runs/53291272109/job/165036030272) | [2s](https://github.com/iree-org/iree/actions/runs/53291272109/job/165036030272) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (python) | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966109) | [2s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966109) | [2s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966109) | 1 |
| `dynamic/pages/pages-build-deployment` | build | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165088962911) | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165088962911) | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165088962911) | 1 |
| `dynamic/pages/pages-build-deployment` | report-build-status | `ubuntu-latest` | 1 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027875) | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027875) | [2s](https://github.com/iree-org/iree/actions/runs/53308137855/job/165089027875) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (actions) | `ubuntu-latest` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966391) | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966391) | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966391) | 1 |
| `dynamic/github-code-scanning/codeql` | Analyze (javascript) | `ubuntu-latest` | 1 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966322) | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966322) | [1s](https://github.com/iree-org/iree/actions/runs/53308138755/job/165088966322) | 1 |
| `.github/workflows/ci.yml` | runtime_small | `ubuntu-24.04` | 1 | 0 | — | — | 0s | 0s | 0s | 0 |
| `.github/workflows/ci.yml` | runtime_wasm :: wasm32 | `ubuntu-24.04` | 1 | 0 | — | — | 0s | 0s | 0s | 0 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 110 | 0% (0/110) |  | 2d22h ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 130 | 0% (0/130) |  | 2d22h ago |

## Alerts

_No active alerts._

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
