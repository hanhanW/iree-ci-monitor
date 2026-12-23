# iree-ci-monitor

_Updated: 2026-12-23 15:06 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,iree-r9700` | self-hosted | 3 | 0 | — | — | 0 | [14m05s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750460864) | [27m21s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 6 | 0 | — | — | 0 | [8m48s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461358) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 6 | 0 | — | — | 0 | [13m17s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461512) | [18m52s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847155) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 6 | 0 | — | — | 0 | [14m04s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847151) | [18m42s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461694) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [6m03s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461156) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461097) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | 0% (0/2) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 6 | 0 | — | — | 0 | [2m37s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846664) | [7m14s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847059) | 0% (0/4) | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 20 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743391525) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | 0% (0/14) | 20 |
| `macos-15` | github-hosted | 9 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621425) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | 0% (0/6) | 9 |
| `ubuntu-latest` | github-hosted | 12 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51344253427/job/158623169913) | [8s](https://github.com/iree-org/iree/actions/runs/51378921747/job/158743240609) | 0% (0/6) | 12 |
| `ubuntu-24.04-arm` | github-hosted | 9 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621136) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188246) | 0% (0/6) | 9 |
| `ubuntu-24.04` | github-hosted | 71 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743390223) | [3s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358316) | 0% (0/41) | 68 |
| `windows-2022` | github-hosted | 9 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743390935) | [3s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188174) | 0% (0/6) | 9 |
| `azure-windows-scale` | ossci | 3 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743391417) | [1s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188457) | 0% (0/2) | 3 |
| `Linux,X64,iree-w7900` | self-hosted | 3 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 3 | 0 | — | — | [14m05s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750460864) | [27m21s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | [27m21s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 3 | 0 | — | — | [19m31s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461523) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [9m36s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358483) | [18m52s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847155) | [18m52s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847155) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [14m04s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847151) | [18m42s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461694) | [18m42s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461694) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [14m20s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359295) | [16m37s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846750) | [16m37s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846750) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [15m16s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847204) | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 3 | 0 | — | — | [8m48s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461358) | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 3 | 0 | — | — | [6m03s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461156) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461097) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [4m00s](https://github.com/iree-org/iree/actions/runs/51378925098/job/158750461240) | [7m14s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847059) | [7m14s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847059) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [2m37s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846664) | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 2 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743391578) | [3m22s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622186) | [3m22s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622186) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743391450) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188380) | [3m09s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622370) | [3m09s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622370) | 3 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743390598) | [1m33s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621790) | [1m33s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621790) | 3 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 3 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743390289) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188049) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188049) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 3 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51378925240/job/158743390968) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 3 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621425) | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | 3 |
| `dynamic/github-code-scanning/codeql` | Analyze (actions) | `ubuntu-latest` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51378921747/job/158743239953) | [22s](https://github.com/iree-org/iree/actions/runs/51343187980/job/158619455988) | [22s](https://github.com/iree-org/iree/actions/runs/51343187980/job/158619455988) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188292) | [20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621977) | [20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621977) | 3 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 542 | 0% (0/542) |  | 45m27s ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 450 | 0% (0/450) |  | 49m38s ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
