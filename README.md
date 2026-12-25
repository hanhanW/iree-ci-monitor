# iree-ci-monitor

_Updated: 2026-12-25 06:01 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [12m20s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666088) | [19m20s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591925) | 0% (0/1) | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 3 | 0 | — | — | 0 | [13m25s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591946) | [18m10s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666124) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 6 | 0 | — | — | 0 | [9m50s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701676) | [17m51s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666297) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [12m17s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701633) | [16m53s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666149) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 6 | 0 | — | — | 0 | [13m34s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701680) | [16m04s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666282) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 6 | 0 | — | — | 0 | [9m59s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666339) | [13m59s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701791) | 0% (0/2) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 6 | 0 | — | — | 0 | [8m18s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035592274) | [11m37s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701697) | 0% (0/2) | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 21 | 0 | — | — | 0 | [1m17s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267208) | [1m50s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267234) | 11% (1/9) | 21 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m23s](https://github.com/iree-org/iree/actions/runs/51761694070/job/160018179484) | [1m23s](https://github.com/iree-org/iree/actions/runs/51761694070/job/160018179484) | 0% (0/1) | 1 |
| `ubuntu-latest` | github-hosted | 6 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51763500070/job/160023951119) | [14s](https://github.com/iree-org/iree/actions/runs/51763500070/job/160023951488) | 0% (0/3) | 6 |
| `ubuntu-24.04-arm` | github-hosted | 12 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976147) | [5s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032266946) | 0% (0/3) | 12 |
| `macos-15` | github-hosted | 12 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095975890) | [4s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078590035) | 0% (0/3) | 12 |
| `ubuntu-24.04` | github-hosted | 81 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666177) | [3s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267013) | 0% (0/25) | 79 |
| `windows-2022` | github-hosted | 11 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589896) | [3s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765388) | 0% (0/3) | 11 |
| `azure-windows-scale` | ossci | 3 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078590091) | [1s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976172) | 0% (0/1) | 3 |
| `Linux,X64,iree-w7900` | self-hosted | 3 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 3 | 0 | — | — | [12m20s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666088) | [19m20s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591925) | [19m20s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591925) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 3 | 0 | — | — | [13m25s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591946) | [18m10s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666124) | [18m10s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666124) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 3 | 0 | — | — | [13m05s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035592176) | [17m51s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666297) | [17m51s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666297) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 3 | 0 | — | — | [12m17s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701633) | [16m53s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666149) | [16m53s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666149) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [15m50s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035592144) | [16m04s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666282) | [16m04s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666282) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [7m27s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591916) | [14m22s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701769) | [14m22s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701769) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [13m35s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591905) | [13m59s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701791) | [13m59s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701791) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035591931) | [13m37s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666183) | [13m37s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666183) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [9m59s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666339) | [13m10s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701789) | [13m10s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701789) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [10m47s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666150) | [11m37s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701697) | [11m37s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160098701697) | 2 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [8m18s](https://github.com/iree-org/iree/actions/runs/51766058893/job/160035592274) | [11m19s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666233) | [11m19s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160081666233) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 3 | 0 | — | — | [1m17s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267208) | [2m57s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976191) | [2m57s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976191) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 3 | 0 | — | — | [1m30s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078590070) | [1m50s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267234) | [1m50s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267234) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 3 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267081) | [1m46s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976181) | [1m46s](https://github.com/iree-org/iree/actions/runs/51785909294/job/160095976181) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 3 | 0 | — | — | [1m20s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267198) | [1m31s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589938) | [1m31s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589938) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 1 | 0 | — | — | [1m30s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589922) | [1m30s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589922) | [1m30s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589922) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 3 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51785909271/job/160095947369) | [1m29s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160078600901) | [1m29s](https://github.com/iree-org/iree/actions/runs/51780469942/job/160078600901) | 3 |
| `.github/workflows/ci_linux_arm64_clang.yml` | linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/51761694070/job/160018179484) | [1m23s](https://github.com/iree-org/iree/actions/runs/51761694070/job/160018179484) | [1m23s](https://github.com/iree-org/iree/actions/runs/51761694070/job/160018179484) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 3 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/51780469877/job/160078589842) | [1m20s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267183) | [1m20s](https://github.com/iree-org/iree/actions/runs/51766058920/job/160032267183) | 3 |
| `.github/workflows/ci_linux_x64_clang_tsan.yml` | linux_x64_clang_tsan | `azure-linux-scale` | 1 | 0 | — | — | [40s](https://github.com/iree-org/iree/actions/runs/51761684689/job/160018148506) | [40s](https://github.com/iree-org/iree/actions/runs/51761684689/job/160018148506) | [40s](https://github.com/iree-org/iree/actions/runs/51761684689/job/160018148506) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 397 | 0% (0/397) |  | 58m25s ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 474 | 0% (0/474) |  | 59m03s ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
