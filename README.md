# iree-ci-monitor

_Updated: 2026-12-27 14:22 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [11m27s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056750) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056714) | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [6m07s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056787) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | — | `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | — | 6 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395158) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | — | 3 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | — | 3 |
| `ubuntu-24.04` | github-hosted | 23 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395023) | [3s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394894) | — | 22 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394997) | [3s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394952) | — | 3 |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056501) | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056501) | — | `shark75-ci` |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395251) | [1s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395251) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [11m27s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056750) | [11m27s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056750) | [11m27s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056750) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [6m07s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056787) | [6m07s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056787) | [6m07s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056787) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [2m06s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395198) | [2m06s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395198) | [2m06s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395198) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395115) | [7s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395115) | [7s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395115) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395158) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395158) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395158) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395141) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395141) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395141) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395034) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395034) | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395034) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 285 | 0% (0/285) |  | 9h32m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 330 | 0% (0/330) |  | 9h32m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
