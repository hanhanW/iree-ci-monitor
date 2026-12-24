# iree-ci-monitor

_Updated: 2026-12-23 22:15 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [9m36s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358483) | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | — | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [13m30s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359082) | [14m20s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359295) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | — | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358556) | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | — | `shark55-ci`, `shark75-ci` |
| `macos-15` | github-hosted | 5 | 0 | — | — | 1 | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | — | 5 |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188391) | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188380) | — | 6 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/51515177809/job/159205881723) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188246) | — | 6 |
| `ubuntu-24.04` | github-hosted | 33 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359083) | [3s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358823) | 0% (0/4) | 33 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/51515177809/job/159205881747) | [3s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188174) | — | 5 |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358230) | [2s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358230) | — | `shark75-ci` |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188457) | [1s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188457) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | [20m05s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359415) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | [15m35s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359113) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [14m20s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359295) | [14m20s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359295) | [14m20s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359295) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [13m30s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359082) | [13m30s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359082) | [13m30s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982359082) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [9m36s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358483) | [9m36s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358483) | [9m36s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358483) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | [9m15s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358732) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | [8m18s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358399) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | [7m57s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358896) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | [6m43s](https://github.com/iree-org/iree/actions/runs/51383064836/job/158982358364) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188049) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188049) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188049) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | [35s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188241) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | [34s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188127) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188292) | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188292) | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188292) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188380) | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188380) | [7s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188380) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188391) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188391) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188391) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188557) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188557) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188557) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188246) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188246) | [6s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188246) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188154) | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188154) | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188154) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188176) | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188176) | [5s](https://github.com/iree-org/iree/actions/runs/51383064747/job/158978188176) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/51515177809/job/159205881579) | [4s](https://github.com/iree-org/iree/actions/runs/51515177809/job/159205881579) | [4s](https://github.com/iree-org/iree/actions/runs/51515177809/job/159205881579) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 495 | 0% (0/495) |  | 7h54m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 409 | 0% (0/409) |  | 7h58m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
