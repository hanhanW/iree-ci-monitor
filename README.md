# iree-ci-monitor

_Updated: 2026-12-07 18:10 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [20m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879184) | [28m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879224) | — | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [7m19s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879388) | [17m32s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879209) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879073) | [16m40s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879373) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [14m07s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879210) | [14m07s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879210) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [13m06s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879277) | [13m06s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879277) | — | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [8m08s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878978) | [8m08s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878978) | — | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878777) | [4m30s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879232) | — | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109967) | [1m31s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147039113624) | — | 6 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109313) | [5s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109152) | — | 3 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109142) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109196) | — | 3 |
| `ubuntu-24.04` | github-hosted | 37 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879193) | [3s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878976) | — | 31 |
| `ubuntu-latest` | github-hosted | 10 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47937068427/job/147040450322) | [3s](https://github.com/iree-org/iree/actions/runs/47937068427/job/147040450245) | 0% (0/1) | 10 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109069) | [2s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109195) | — | 3 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110216) | [1s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110216) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [28m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879224) | [28m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879224) | [28m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879224) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [20m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879184) | [20m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879184) | [20m53s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879184) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [17m32s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879209) | [17m32s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879209) | [17m32s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879209) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [16m40s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879373) | [16m40s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879373) | [16m40s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879373) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [14m07s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879210) | [14m07s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879210) | [14m07s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879210) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [13m06s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879277) | [13m06s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879277) | [13m06s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879277) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [8m08s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878978) | [8m08s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878978) | [8m08s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044878978) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [7m19s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879388) | [7m19s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879388) | [7m19s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879388) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [4m30s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879232) | [4m30s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879232) | [4m30s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147044879232) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [1m31s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147039113624) | [1m31s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147039113624) | [1m31s](https://github.com/iree-org/iree/actions/runs/47936653184/job/147039113624) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [1m28s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109950) | [1m28s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109950) | [1m28s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109950) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110100) | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110100) | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110100) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109967) | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109967) | [8s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109967) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110138) | [7s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110138) | [7s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039110138) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109152) | [5s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109152) | [5s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109152) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039108907) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039108907) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039108907) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109313) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109313) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109313) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109142) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109142) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109142) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109196) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109196) | [4s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147039109196) | 1 |
| `.github/workflows/ci.yml` | ci_summary / summary | `ubuntu-24.04` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/47937360061/job/147041664483) | [3s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147070563673) | [3s](https://github.com/iree-org/iree/actions/runs/47936652875/job/147070563673) | 3 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 32 | 0% (0/32) |  | 2h47m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 24 | 4% (1/24) |  | 2h54m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
