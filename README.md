# iree-ci-monitor

_Updated: 2026-12-10 14:56 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1201` | self-hosted | 8 | 0 | — | — | 0 | [11m31s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459448) | [27m43s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561214) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 8 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840782) | 2026-12-10 14:55 PST | 1 | [17m05s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840987) | [24m33s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560835) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 4 | 0 | — | — | 1 | [13m18s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560364) | [18m58s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840758) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 8 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840772) | 2026-12-10 14:55 PST | 0 | [12m22s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270594) | [17m36s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561159) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 4 | 0 | — | — | 0 | [10m07s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459432) | [12m44s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560420) | 0% (0/1) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 8 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840742) | 2026-12-10 14:55 PST | 0 | [4m13s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840867) | [9m51s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270814) | 0% (0/2) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 4 | 0 | — | — | 0 | [1m44s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459413) | [8m10s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561031) | 0% (0/1) | `shark75-ci` |
| `azure-linux-scale` | ossci | 25 | 0 | — | — | 1 | [31s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065263) | [2m16s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148554) | 14% (1/7) | 25 |
| `ubuntu-24.04-arm` | github-hosted | 12 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564064988) | [5s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148151) | 0% (0/3) | 12 |
| `macos-15` | github-hosted | 12 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380164598) | [5s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430514583) | 0% (0/3) | 12 |
| `ubuntu-24.04` | github-hosted | 86 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840478) | [3s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149530901643) | 5% (1/20) | 84 |
| `windows-2022` | github-hosted | 12 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065022) | [3s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430515099) | 0% (0/3) | 12 |
| `ubuntu-latest` | github-hosted | 18 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/48661650965/job/149563862231) | [3s](https://github.com/iree-org/iree/actions/runs/48624162371/job/149430210926) | 0% (0/3) | 18 |
| `azure-windows-scale` | ossci | 4 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065712) | [2s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430515567) | 0% (0/1) | 4 |
| `Linux,X64,iree-w7900` | self-hosted | 4 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840742) | 2026-12-10 14:55 PST | `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | `users/phemashekar/riscv32-ci` | pull_request |
| [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840772) | 2026-12-10 14:55 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `users/phemashekar/riscv32-ci` | pull_request |
| [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840782) | 2026-12-10 14:55 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `users/phemashekar/riscv32-ci` | pull_request |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [13m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840799) | [27m43s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561214) | [27m43s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561214) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 4 | 0 | — | — | [17m05s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840987) | [24m33s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560835) | [24m33s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560835) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840742) | 2026-12-10 14:55 PST | [4m18s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459500) | [7m13s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270243) | [7m13s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270243) | 2 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 4 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840782) | 2026-12-10 14:55 PST | [17m27s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270516) | [21m09s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561063) | [21m09s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561063) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 4 | 1 | [23m46s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840772) | 2026-12-10 14:55 PST | [12m27s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459878) | [17m36s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561159) | [17m36s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561159) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 4 | 0 | — | — | [13m18s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560364) | [18m58s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840758) | [18m58s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840758) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [11m31s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459448) | [18m41s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560798) | [18m41s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560798) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 4 | 0 | — | — | [9m31s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569841039) | [13m11s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270847) | [13m11s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270847) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 4 | 0 | — | — | [10m07s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459432) | [12m44s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560420) | [12m44s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386560420) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 0 | — | — | [4m13s](https://github.com/iree-org/iree/actions/runs/48661657370/job/149569840867) | [9m51s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270814) | [9m51s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149499270814) | 2 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 4 | 0 | — | — | [1m44s](https://github.com/iree-org/iree/actions/runs/48624173740/job/149437459413) | [8m10s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561031) | [8m10s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149386561031) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 4 | 0 | — | — | [1m17s](https://github.com/iree-org/iree/actions/runs/48610169194/job/149380236115) | [2m34s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149491286407) | [2m34s](https://github.com/iree-org/iree/actions/runs/48641220632/job/149491286407) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 4 | 0 | — | — | [12s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065084) | [2m16s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148554) | [2m16s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148554) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 4 | 0 | — | — | [1m20s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065544) | [1m43s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148663) | [1m43s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148663) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 1 | 0 | — | — | [1m21s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165056) | [1m21s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165056) | [1m21s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165056) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 4 | 0 | — | — | [1m18s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065586) | [1m19s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165084) | [1m19s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165084) | 4 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 4 | 0 | — | — | [31s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065263) | [1m18s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165409) | [1m18s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165409) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 4 | 0 | — | — | [51s](https://github.com/iree-org/iree/actions/runs/48610168781/job/149380165102) | [1m18s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065473) | [1m18s](https://github.com/iree-org/iree/actions/runs/48661657382/job/149564065473) | 4 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 4 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148151) | [7s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430515208) | [7s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430515208) | 4 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 4 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/48641220673/job/149491148335) | [5s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430514583) | [5s](https://github.com/iree-org/iree/actions/runs/48624173499/job/149430514583) | 4 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 256 | 5% (13/255) | yes | running |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 329 | 0% (0/328) | yes | running |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
