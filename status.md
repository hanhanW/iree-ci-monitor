# Status detail

_Updated: 2026-12-30 22:35 PST_ — watching `iree-org/iree`, queue samples = last 10h, queued observations = up to 3d

## Per-label metrics

| label | type | jobs | queued | oldest queued | seen | running | oldest running | avg | p50 | p95 | max | all-jobs fail | main-only fail | runners | SPOF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---:|
| `macos-15` | github-hosted | 2 | 0 | — | — | 1 | [1h25m](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | 4s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | 0% (0/1) | — | 2 |  |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 2 | [1h25m](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | 5s | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | 0% (0/1) | — | 3 |  |
| `ubuntu-24.04` | github-hosted | 12 | 0 | — | — | 2 | [1h25m](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | 2s | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | 0% (0/10) | 0% (0/4) | 12 |  |
| `windows-2022` | github-hosted | 2 | 0 | — | — | 1 | [1h25m](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | 0% (0/1) | — | 2 |  |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time

Aggregated by workflow file/name, job name, and exact `runs-on` label set. This exposes cases where one CI job is constrained more tightly than the broader label pool.

| workflow | job | labels | type | jobs | queued | oldest queued | seen | running | avg | p50 | p95 | max | runners |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-runtime-pkg Package | `macos-15` | github-hosted | 1 | 0 | — | — | 0 | 6s | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | [6s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580964) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | github-hosted | 1 | 0 | — | — | 1 | 5s | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580865) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | github-hosted | 1 | 0 | — | — | 1 | 5s | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580891) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | github-hosted | 1 | 0 | — | — | 0 | 5s | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | [5s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580886) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build main-dist-linux Package | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 1 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580883) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-core-pkg Package | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793581001) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-runtime-pkg Package | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580850) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-tf-compiler-tools-pkg Package | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580905) | 1 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | github-hosted | 1 | 0 | — | — | 1 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580956) | 1 |
| `.github/workflows/candidate_release.yml` | Build / setup_metadata | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793474201) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-compiler-pkg Package | `windows-2022` | github-hosted | 1 | 0 | — | — | 1 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | [3s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580868) | 1 |
| `.github/workflows/pull_request_greeter.yml` | pr-greeter | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 3s | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | [3s](https://github.com/iree-org/iree/actions/runs/52865634554/job/163658017691) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-x86_64 :: Build py-compiler-pkg Package | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 1 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580916) | 1 |
| `.github/workflows/candidate_release.yml` | Build / windows :: Build py-runtime-pkg Package | `windows-2022` | github-hosted | 1 | 0 | — | — | 0 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793580888) | 1 |
| `.github/workflows/candidate_release.yml` | Compute versions | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | [2s](https://github.com/iree-org/iree/actions/runs/52906463471/job/163793369649) | 1 |
| `.github/workflows/samples.yml` | colab | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066219) | 1 |
| `.github/workflows/samples.yml` | samples | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | [2s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163771066479) | 1 |
| `.github/workflows/schedule_candidate_release.yml` | Tag candidate release | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 2s | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | [2s](https://github.com/iree-org/iree/actions/runs/52906374096/job/163793062117) | 1 |
| `.github/workflows/samples.yml` | samples_summary / summary | `ubuntu-24.04` | github-hosted | 1 | 0 | — | — | 0 | 1s | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | [1s](https://github.com/iree-org/iree/actions/runs/52899654350/job/163775274766) | 1 |

## Per-runner metrics (self-hosted, last 7d)

Only runners that served at least one label with ≤ 15 distinct runners in the lookback window are listed. Ephemeral auto-scaler workers (ubuntu-*, azure-*, macos-*, mi325, etc.) are summarized by label above.

| runner | labels | jobs | ok | fail | cancelled | fail rate | running | last seen |
|---|---|---:|---:|---:|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 142 | 141 | 0 | 1 | 0% |  | 10h16m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 164 | 164 | 0 | 0 | 0% |  | 10h18m ago |

## Alerts

_No active alerts._

## Methodology

- Window: last 10 hours of job records for queue-time percentiles and failure metrics; queued observations are scanned for 3 days; last 7 days for runner metrics and SPOF.
- Timestamps rendered in `America/Los_Angeles` local time; underlying records are UTC.
- Queue time: `started_at - created_at`. Skipped jobs excluded.
- Queued: jobs with `status == queued` or `waiting` (not yet assigned a runner).
- Running: jobs with `status == in_progress` (runner assigned, executing).
- Oldest queued: `collected_at - created_at` for the oldest job observed with `status == queued` or `waiting`. This is only updated by collection; rerunning the reporter does not inflate stale queued snapshots.
- Workflow/job waiting time: same queue-time definition, grouped by stable workflow id/name + job name + exact label set. Older records collected before `workflow_path` was stored fall back to `workflow_name`.
- All-jobs fail rate: over every completed job (PR + push + schedule).
- Main-only fail rate: subset where `head_branch == main` and `event != pull_request` — post-merge, scheduled, and workflow_dispatch runs. PR noise excluded.
- Runner type:
  - `self-hosted`: persistent physical hosts managed by the IREE infra team (shark fleet, `iree-mi308-1`, etc.). The `runners` count is the number of physical boxes.
  - `github-hosted`: GitHub's standard runner pool (`ubuntu-*`, `macos-*`, `windows-*`) and Actions Hosting partners (`ah-*`). Ephemeral — one worker per job.
  - `ossci`: org-managed autoscaler pools (`azure-*`, `*-ossci-iree-org`). Ephemeral — one worker per job, so the `runners` count here is really "pod spawns in the window" not physical capacity.
- SPOF: label has seen only one distinct `runner_name` in the last 7 days.
- Persistent runner: ran ≥ 5 jobs in the lookback window AND served at least one label with ≤ 15 distinct runners. Ephemeral auto-scaler worker names (which appear once per spawn) are excluded.
- Re-runs: `(job_id, run_attempt)` tuples are distinct; a re-run counts as a new job.

## Alert thresholds

- `queue-starved`: p95 queue > 1h00m
- `stale-queued`: oldest observed queued job (not yet started) > 2h00m
- `high-failure-main`: main-only failure rate > 20% with ≥ 10 completed main-only jobs
- `spof`: only one distinct runner in last 7d
