# iree-ci-monitor

_Updated: 2026-12-02 23:36 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [16m33s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155280) | [20m40s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155325) | — | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [2m30s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155218) | [19m15s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155390) | — | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [11m54s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155199) | [11m54s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155199) | — | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [7m55s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155176) | [10m35s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155296) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [9m07s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155128) | [9m07s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155128) | — | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155179) | [7m23s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155335) | — | `shark75-ci` |
| `ubuntu-24.04` | github-hosted | 30 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155382) | [1m26s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728566) | 0% (0/4) | 30 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193279) | [17s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728517) | — | 6 |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728664) | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728737) | — | 6 |
| `macos-15` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728803) | [6s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193303) | — | 5 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728581) | [3s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193280) | — | 5 |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155174) | [1s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155174) | — | `shark55-ci` |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728767) | [1s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728767) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [20m40s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155325) | [20m40s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155325) | [20m40s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155325) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [19m15s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155390) | [19m15s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155390) | [19m15s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155390) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [16m33s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155280) | [16m33s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155280) | [16m33s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155280) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [11m54s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155199) | [11m54s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155199) | [11m54s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155199) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [10m35s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155296) | [10m35s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155296) | [10m35s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155296) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [9m07s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155128) | [9m07s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155128) | [9m07s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155128) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [7m55s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155176) | [7m55s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155176) | [7m55s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155176) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [7m23s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155335) | [7m23s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155335) | [7m23s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155335) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [2m30s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155218) | [2m30s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155218) | [2m30s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144068155218) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 1 | 0 | — | — | [1m32s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728653) | [1m32s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728653) | [1m32s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728653) | 1 |
| `.github/workflows/ci.yml` | runtime_wasm :: wasm32 | `ubuntu-24.04` | 1 | 0 | — | — | [1m26s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728566) | [1m26s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728566) | [1m26s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728566) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [17s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728517) | [17s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728517) | [17s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728517) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728699) | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728699) | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728699) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728737) | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728737) | [8s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728737) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728664) | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728664) | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728664) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728752) | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728752) | [7s](https://github.com/iree-org/iree/actions/runs/47051308599/job/144063728752) | 1 |
| `.github/workflows/build_package.yml` | macos :: Build py-runtime-pkg Package | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193303) | [6s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193303) | [6s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193303) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144063745647) | [6s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144063745647) | [6s](https://github.com/iree-org/iree/actions/runs/47051308563/job/144063745647) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193279) | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193279) | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193279) | 1 |
| `.github/workflows/build_package.yml` | linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193552) | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193552) | [5s](https://github.com/iree-org/iree/actions/runs/47041021059/job/144029193552) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 61 | 0% (0/61) |  | 22m35s ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 51 | 2% (1/51) |  | 34m03s ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
