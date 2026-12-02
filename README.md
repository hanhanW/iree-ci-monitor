# iree-ci-monitor

_Updated: 2026-12-01 18:47 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [39m57s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777373) | [2h24m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777422) | — | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [1h54m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777427) | [1h58m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777401) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [45m59s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777417) | [52m52s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777584) | — | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [36m33s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777099) | [36m33s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777099) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [11m36s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777060) | [11m36s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777060) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [10m29s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777262) | [10m29s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777262) | — | `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869926) | [2m01s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142943927327) | — | 6 |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [56s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777214) | [1m11s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777300) | — | `shark55-ci`, `shark75-ci` |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869774) | [10s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869551) | — | 3 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869756) | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869768) | — | 3 |
| `ubuntu-24.04` | github-hosted | 21 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777477) | [3s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869398) | — | 20 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869706) | [2s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869743) | — | 3 |
| `ubuntu-latest` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/46731467836/job/142943693780) | [2s](https://github.com/iree-org/iree/actions/runs/46731467836/job/142943693821) | — | 3 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869988) | [1s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869988) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [2h24m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777422) | [2h24m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777422) | [2h24m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777422) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [1h58m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777401) | [1h58m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777401) | [1h58m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777401) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [1h54m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777427) | [1h54m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777427) | [1h54m](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777427) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [52m52s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777584) | [52m52s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777584) | [52m52s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777584) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [45m59s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777417) | [45m59s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777417) | [45m59s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777417) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [39m57s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777373) | [39m57s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777373) | [39m57s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777373) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [36m33s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777099) | [36m33s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777099) | [36m33s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777099) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [11m36s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777060) | [11m36s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777060) | [11m36s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777060) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [10m29s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777262) | [10m29s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777262) | [10m29s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777262) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [2m01s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142943927327) | [2m01s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142943927327) | [2m01s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142943927327) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [1m52s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943870099) | [1m52s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943870099) | [1m52s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943870099) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [1m32s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869820) | [1m32s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869820) | [1m32s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869820) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869811) | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869811) | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869811) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869926) | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869926) | [1m21s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869926) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [1m11s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777300) | [1m11s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777300) | [1m11s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777300) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [56s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777214) | [56s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777214) | [56s](https://github.com/iree-org/iree/actions/runs/46731477421/job/142950777214) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [10s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869551) | [10s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869551) | [10s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869551) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869768) | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869768) | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869768) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869756) | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869756) | [6s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869756) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869677) | [5s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869677) | [5s](https://github.com/iree-org/iree/actions/runs/46731477584/job/142943869677) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 60 | 0% (0/60) |  | 4h18m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 52 | 4% (2/52) |  | 5h40m ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 2h24m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 1h58m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
