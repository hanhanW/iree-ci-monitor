# iree-ci-monitor

_Updated: 2026-12-12 20:33 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1201` | self-hosted | 2 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384300) | 2026-12-12 20:33 PST | 1 | [10m14s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384348) | [10m14s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384348) | — | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 1 | [1s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384316) | [7m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384346) | — | `shark55-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 3 | [19s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395912) | [6m03s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150925405718) | — | 6 |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384325) | 2026-12-12 20:33 PST | 0 | [3m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384206) | [3m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384206) | — | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384311) | 2026-12-12 20:33 PST | 0 | [2m16s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384340) | [2m16s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384340) | — | `shark55-ci` |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395758) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395783) | — | 3 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395666) | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395850) | — | 3 |
| `ubuntu-24.04` | github-hosted | 19 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384335) | [2s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395914) | — | 19 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395790) | [2s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395828) | — | 3 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 1 | [1s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395899) | [1s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395899) | — | 1 |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384266) | [1s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384266) | — | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384345) | 2026-12-12 20:33 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384365) | 2026-12-12 20:33 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384300) | 2026-12-12 20:33 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `heap-split-aligned-free` | pull_request |
| [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384311) | 2026-12-12 20:33 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `heap-split-aligned-free` | pull_request |
| [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384325) | 2026-12-12 20:33 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | `heap-split-aligned-free` | pull_request |
| [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384345) | 2026-12-12 20:33 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `heap-split-aligned-free` | pull_request |
| [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384365) | 2026-12-12 20:33 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `heap-split-aligned-free` | pull_request |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384365) | 2026-12-12 20:33 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384345) | 2026-12-12 20:33 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384325) | 2026-12-12 20:33 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384300) | 2026-12-12 20:33 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 1 | [10m43s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384311) | 2026-12-12 20:33 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [10m14s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384348) | [10m14s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384348) | [10m14s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384348) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [7m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384346) | [7m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384346) | [7m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384346) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [6m03s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150925405718) | [6m03s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150925405718) | [6m03s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150925405718) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [3m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384206) | [3m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384206) | [3m56s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384206) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [2m16s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384340) | [2m16s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384340) | [2m16s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384340) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [1m43s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395921) | [1m43s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395921) | [1m43s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395921) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [1m41s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395855) | [1m41s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395855) | [1m41s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395855) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [19s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395912) | [19s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395912) | [19s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395912) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395926) | [6s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395926) | [6s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395926) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395650) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395650) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395650) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395758) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395758) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395758) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395783) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395783) | [4s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395783) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395666) | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395666) | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395666) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395850) | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395850) | [3s](https://github.com/iree-org/iree/actions/runs/49065068092/job/150925395850) | 1 |
| `.github/workflows/pkgci.yml` | Unit Test / Linux (x86_64) | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384176) | [3s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384176) | [3s](https://github.com/iree-org/iree/actions/runs/49065068063/job/150929384176) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 372 | 4% (13/371) | yes | running |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 456 | 0% (0/455) | yes | running |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
