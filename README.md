# iree-ci-monitor

_Updated: 2026-12-27 05:28 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 4 | 0 | — | — | 0 | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 4 | 0 | — | — | 0 | [11m53s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049005) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 4 | 0 | — | — | 0 | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | [16m06s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049141) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 2 | 0 | — | — | 0 | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | [15m16s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048933) | — | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 4 | 0 | — | — | 0 | [9m17s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049053) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048913) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | — | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056501) | [6m03s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048768) | — | `shark75-ci` |
| `azure-linux-scale` | ossci | 12 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161083000268) | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | — | 12 |
| `ubuntu-24.04-arm` | github-hosted | 9 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | [7s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999699) | — | 9 |
| `macos-15` | github-hosted | 8 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395141) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | — | 8 |
| `windows-2022` | github-hosted | 8 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394891) | [4s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999668) | — | 8 |
| `ubuntu-24.04` | github-hosted | 57 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999605) | [3s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056772) | 0% (0/1) | 55 |
| `azure-windows-scale` | ossci | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161083000255) | [1s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395251) | — | 2 |
| `Linux,X64,iree-w7900` | self-hosted | 2 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048871) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | [16m59s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056713) | 2 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 2 | 0 | — | — | [11m23s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048882) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | [16m29s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056738) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056714) | [16m06s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049141) | [16m06s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049141) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 2 | 0 | — | — | [10m35s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048886) | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | [15m41s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056734) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 2 | 0 | — | — | [6m55s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056715) | [15m16s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048933) | [15m16s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048933) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 2 | 0 | — | — | [9m17s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049053) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | [12m58s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056760) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 2 | 0 | — | — | [11m27s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056750) | [11m53s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049005) | [11m53s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049005) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048913) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | [10m10s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056755) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 2 | 0 | — | — | [6m07s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056787) | [8m30s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048876) | [8m30s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048876) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 2 | 0 | — | — | [5m43s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086049041) | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | [8m13s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056553) | 2 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161127056501) | [6m03s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048768) | [6m03s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161086048768) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 2 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999973) | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | [2m15s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395099) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 2 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161083000268) | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | [2m14s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395254) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 2 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161083000205) | [2m06s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395198) | [2m06s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395198) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 2 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161083000128) | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | [23s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395253) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 2 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999888) | [7s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395115) | [7s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395115) | 2 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 2 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124395043) | [7s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999699) | [7s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999699) | 2 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 2 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999527) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | [6s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394879) | 2 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 2 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/52108041333/job/161124391637) | [6s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161083004689) | [6s](https://github.com/iree-org/iree/actions/runs/52095147917/job/161083004689) | 2 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 2 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52095148059/job/161082999495) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | [5s](https://github.com/iree-org/iree/actions/runs/52108041375/job/161124394883) | 2 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 285 | 0% (0/285) |  | 38m14s ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 330 | 0% (0/330) |  | 38m39s ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
