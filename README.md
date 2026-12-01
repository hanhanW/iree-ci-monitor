# iree-ci-monitor

_Updated: 2026-11-30 18:21 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [19m49s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741574) | [19m49s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741574) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [13m08s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741658) | [18m54s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741525) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741700) | [14m17s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741626) | — | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [12m55s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741672) | [12m55s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741672) | — | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [6m53s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741972) | [12m32s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741599) | — | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741608) | [11m15s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741694) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [7m06s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741487) | [7m06s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741487) | — | `shark75-ci` |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m23s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613677) | [1m23s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613677) | — | 1 |
| `azure-linux-scale` | ossci | 8 | 0 | — | — | 0 | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613628) | [37s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613710) | — | 8 |
| `macos-15` | github-hosted | 4 | 0 | — | — | 1 | [11s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613722) | [14s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613265) | — | 4 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613493) | [4s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613526) | — | 3 |
| `ubuntu-24.04` | github-hosted | 23 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209428092) | [3s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741951) | — | 22 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613431) | [2s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613285) | — | 3 |
| `ubuntu-latest` | github-hosted | 1 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46519573844/job/142204373154) | [2s](https://github.com/iree-org/iree/actions/runs/46519573844/job/142204373154) | 0% (0/1) | 1 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613735) | [1s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613735) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [19m49s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741574) | [19m49s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741574) | [19m49s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741574) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [18m54s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741525) | [18m54s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741525) | [18m54s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741525) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [14m17s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741626) | [14m17s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741626) | [14m17s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741626) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [13m08s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741658) | [13m08s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741658) | [13m08s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741658) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [12m55s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741672) | [12m55s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741672) | [12m55s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741672) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [12m32s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741599) | [12m32s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741599) | [12m32s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741599) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [11m15s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741694) | [11m15s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741694) | [11m15s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741694) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [7m06s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741487) | [7m06s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741487) | [7m06s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741487) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [6m53s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741972) | [6m53s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741972) | [6m53s](https://github.com/iree-org/iree/actions/runs/46521002249/job/142213741972) | 1 |
| `.github/workflows/ci.yml` | linux_arm64_clang / linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613677) | [1m23s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613677) | [1m23s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613677) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [37s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613710) | [37s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613710) | [37s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613710) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [14s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613265) | [14s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613265) | [14s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613265) | 1 |
| `.github/workflows/ci.yml` | macos_arm64_clang / macos_arm64_clang | `macos-15` | 1 | 0 | — | — | [11s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613722) | [11s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613722) | [11s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613722) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613540) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613540) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613540) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613711) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613711) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613711) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613628) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613628) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613628) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_tsan / linux_x64_clang_tsan | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613659) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613659) | [8s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613659) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613558) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613558) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613558) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613550) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613550) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613550) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613630) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613630) | [7s](https://github.com/iree-org/iree/actions/runs/46521002427/job/142209613630) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 72 | 0% (0/72) |  | 4h01m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 62 | 6% (4/62) |  | 4h07m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
