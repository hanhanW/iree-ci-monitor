# iree-ci-monitor

_Updated: 2026-12-13 13:47 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [17m05s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681314) | [17m05s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681314) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [4m59s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681302) | [16m06s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681387) | — | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [10m43s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681315) | [15m12s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681360) | — | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [10m20s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681116) | [10m20s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681116) | — | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [1m26s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681287) | [9m19s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681400) | — | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681070) | [7m34s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681270) | — | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609432) | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609558) | — | 6 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609307) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609406) | — | 3 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609420) | [4s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609319) | — | 3 |
| `ubuntu-24.04` | github-hosted | 21 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681120) | [3s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151232992967) | — | 21 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609422) | [3s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609353) | — | 3 |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681222) | [2s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681222) | — | `shark75-ci` |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609526) | [1s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609526) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [17m05s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681314) | [17m05s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681314) | [17m05s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681314) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [16m06s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681387) | [16m06s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681387) | [16m06s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681387) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [15m12s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681360) | [15m12s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681360) | [15m12s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681360) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [10m43s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681315) | [10m43s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681315) | [10m43s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681315) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [10m20s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681116) | [10m20s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681116) | [10m20s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681116) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [9m19s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681400) | [9m19s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681400) | [9m19s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681400) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [7m34s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681270) | [7m34s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681270) | [7m34s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681270) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [4m59s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681302) | [4m59s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681302) | [4m59s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681302) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [1m26s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681287) | [1m26s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681287) | [1m26s](https://github.com/iree-org/iree/actions/runs/49135562689/job/151226681287) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609558) | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609558) | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609558) | 1 |
| `.github/workflows/ci.yml` | setup / setup | `ubuntu-24.04` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223515566) | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223515566) | [7s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223515566) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609432) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609432) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609432) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609429) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609429) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609429) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609478) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609478) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609478) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609543) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609543) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609543) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609307) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609307) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609307) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609406) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609406) | [6s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609406) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609382) | [5s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609382) | [5s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609382) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609319) | [4s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609319) | [4s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151223609319) | 1 |
| `.github/workflows/ci.yml` | ci_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151235708298) | [3s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151235708298) | [3s](https://github.com/iree-org/iree/actions/runs/49135562580/job/151235708298) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 465 | 0% (0/465) |  | 58m22s ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 379 | 3% (13/379) |  | 1h03m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
