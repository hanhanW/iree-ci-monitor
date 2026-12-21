# iree-ci-monitor

_Updated: 2026-12-21 07:38 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 30 | 28 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044026) | 2026-12-21 07:36 PST | 0 | [4h55m](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462309) | [5h29m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958767) | — | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 15 | 8 | [5h15m](https://github.com/iree-org/iree/actions/runs/50777189149/job/156701432497) | 2026-12-21 07:36 PST | 0 | [3h29m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192028) | [5h05m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958487) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 15 | 13 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043682) | 2026-12-21 07:36 PST | 0 | [4h44m](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462125) | [4h53m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657545) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 30 | 14 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044017) | 2026-12-21 07:36 PST | 0 | [2h23m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192284) | [4h52m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657644) | 0% (0/2) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 30 | 16 | [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192245) | 2026-12-21 07:36 PST | 1 | [2h07m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679056924) | [4h39m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657547) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 15 | 2 | [4h38m](https://github.com/iree-org/iree/actions/runs/50765787796/job/156722246003) | 2026-12-21 07:36 PST | 1 | [1h51m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657604) | [4h37m](https://github.com/iree-org/iree/actions/runs/50783550407/job/156720224742) | 0% (0/2) | `shark75-ci` |
| `ubuntu-24.04` | github-hosted | 325 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/50777189041/job/156694168976) | [4m38s](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657700) | 2% (1/42) | 325 |
| `azure-linux-scale` | ossci | 100 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50782222362/job/156712189791) | [4m34s](https://github.com/iree-org/iree/actions/runs/50779494998/job/156703024029) | 6% (1/16) | 100 |
| `azure-windows-scale` | ossci | 16 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50782222362/job/156712189926) | [4m02s](https://github.com/iree-org/iree/actions/runs/50771131091/job/156674189269) | 0% (0/2) | 16 |
| `ubuntu-24.04-arm` | github-hosted | 48 | 0 | — | — | 0 | [15s](https://github.com/iree-org/iree/actions/runs/50777157723/job/156694192528) | [3m17s](https://github.com/iree-org/iree/actions/runs/50782222362/job/156712189667) | 0% (0/6) | 48 |
| `macos-15` | github-hosted | 49 | 0 | — | — | 0 | [23s](https://github.com/iree-org/iree/actions/runs/50782222362/job/156712189545) | [2m51s](https://github.com/iree-org/iree/actions/runs/50765787808/job/156717700824) | 0% (0/7) | 49 |
| `windows-2022` | github-hosted | 48 | 0 | — | — | 0 | [9s](https://github.com/iree-org/iree/actions/runs/50782222362/job/156712189570) | [2m49s](https://github.com/iree-org/iree/actions/runs/50765787808/job/156717678039) | 0% (0/6) | 48 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m49s](https://github.com/iree-org/iree/actions/runs/50768899818/job/156666389336) | [1m49s](https://github.com/iree-org/iree/actions/runs/50768899818/job/156666389336) | 0% (0/1) | 1 |
| `ubuntu-latest` | github-hosted | 21 | 0 | — | — | 0 | [21s](https://github.com/iree-org/iree/actions/runs/50793247408/job/156748554382) | [1m08s](https://github.com/iree-org/iree/actions/runs/50779039737/job/156700425310) | 0% (0/6) | 21 |
| `Linux,X64,gfx1100` | self-hosted | 30 | 30 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043956) | 2026-12-21 07:36 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,iree-w7900` | self-hosted | 15 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043682) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `wasm-generic-ukernel-bitcode` | pull_request |
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043956) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `wasm-generic-ukernel-bitcode` | pull_request |
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044017) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `wasm-generic-ukernel-bitcode` | pull_request |
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044026) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `wasm-generic-ukernel-bitcode` | pull_request |
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044080) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `wasm-generic-ukernel-bitcode` | pull_request |
| [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044113) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `wasm-generic-ukernel-bitcode` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057067) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `L-roro/split-large-computed-tensors-upstream` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057173) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `L-roro/split-large-computed-tensors-upstream` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057208) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `L-roro/split-large-computed-tensors-upstream` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057215) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `L-roro/split-large-computed-tensors-upstream` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057313) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `L-roro/split-large-computed-tensors-upstream` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192103) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `heap-split-aligned-free` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192211) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `heap-split-aligned-free` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192214) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `heap-split-aligned-free` | pull_request |
| [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192245) | 2026-12-21 07:36 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | `heap-split-aligned-free` | pull_request |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 15 | 15 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043956) | 2026-12-21 07:36 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 15 | 15 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044026) | 2026-12-21 07:36 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 15 | 15 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044080) | 2026-12-21 07:36 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 15 | 13 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668043682) | 2026-12-21 07:36 PST | [4h44m](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462125) | [4h53m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657545) | [4h53m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657545) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 15 | 13 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044113) | 2026-12-21 07:36 PST | [4h55m](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462309) | [5h29m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958767) | [5h29m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958767) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 15 | 9 | [6h12m](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044017) | 2026-12-21 07:36 PST | [1h37m](https://github.com/iree-org/iree/actions/runs/50770189531/job/156679057160) | [4h52m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657644) | [4h52m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657644) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 15 | 9 | [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192245) | 2026-12-21 07:36 PST | [1h02m](https://github.com/iree-org/iree/actions/runs/50777157786/job/156698345042) | [4h39m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657547) | [4h39m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657547) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 15 | 7 | [5h53m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192360) | 2026-12-21 07:36 PST | [3h41m](https://github.com/iree-org/iree/actions/runs/50782222324/job/156717025422) | [4h50m](https://github.com/iree-org/iree/actions/runs/50777157786/job/156698345149) | [4h50m](https://github.com/iree-org/iree/actions/runs/50777157786/job/156698345149) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 15 | 5 | [5h50m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958724) | 2026-12-21 07:36 PST | [2h10m](https://github.com/iree-org/iree/actions/runs/50779283064/job/156709758153) | [5h02m](https://github.com/iree-org/iree/actions/runs/50777157786/job/156698345107) | [5h02m](https://github.com/iree-org/iree/actions/runs/50777157786/job/156698345107) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 15 | 8 | [5h15m](https://github.com/iree-org/iree/actions/runs/50777189149/job/156701432497) | 2026-12-21 07:36 PST | [3h29m](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192028) | [5h05m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958487) | [5h05m](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958487) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 15 | 2 | [4h38m](https://github.com/iree-org/iree/actions/runs/50765787796/job/156722246003) | 2026-12-21 07:36 PST | [1h51m](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657604) | [4h37m](https://github.com/iree-org/iree/actions/runs/50783550407/job/156720224742) | [4h38m](https://github.com/iree-org/iree/actions/runs/50773639619/job/156693382449) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: cpu_task | `ubuntu-24.04` | 15 | 0 | — | — | [59s](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192201) | [6m12s](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657596) | [6m48s](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462217) | 15 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: tracy | `ubuntu-24.04` | 16 | 0 | — | — | [1m09s](https://github.com/iree-org/iree/actions/runs/50765787808/job/156717678008) | [6m05s](https://github.com/iree-org/iree/actions/runs/50779040334/job/156701108474) | [9m08s](https://github.com/iree-org/iree/actions/runs/50779494998/job/156703023790) | 16 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 16 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50793253188/job/156748681465) | [5m50s](https://github.com/iree-org/iree/actions/runs/50777189149/job/156694306609) | [11m59s](https://github.com/iree-org/iree/actions/runs/50773639619/job/156682305799) | 16 |
| `.github/workflows/pkgci.yml` | Test RISC-V 64 / riscv64-baremetal | `ubuntu-24.04` | 15 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679191805) | [5m18s](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657627) | [6m41s](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462359) | 15 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_importer | `ubuntu-24.04` | 15 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50767689147/job/156668044121) | [4m53s](https://github.com/iree-org/iree/actions/runs/50779040307/job/156706396121) | [7m47s](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462196) | 15 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 16 | 0 | — | — | [1m11s](https://github.com/iree-org/iree/actions/runs/50779040334/job/156701108772) | [4m34s](https://github.com/iree-org/iree/actions/runs/50779494998/job/156703024029) | [5m44s](https://github.com/iree-org/iree/actions/runs/50773639521/job/156682302894) | 16 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: cpu_llvm_sync_O0 | `ubuntu-24.04` | 15 | 0 | — | — | [40s](https://github.com/iree-org/iree/actions/runs/50771131393/job/156679192217) | [4m27s](https://github.com/iree-org/iree/actions/runs/50778621699/job/156704462268) | [4m40s](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657703) | 15 |
| `.github/workflows/pkgci.yml` | Test PJRT plugin / Build and test (ubuntu-24.04, cuda) | `ubuntu-24.04` | 15 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/50771866929/job/156680958526) | [4m27s](https://github.com/iree-org/iree/actions/runs/50779495068/job/156707657719) | [4m36s](https://github.com/iree-org/iree/actions/runs/50777189149/job/156701432943) | 15 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 16 | 0 | — | — | [2m23s](https://github.com/iree-org/iree/actions/runs/50773639521/job/156682302690) | [4m26s](https://github.com/iree-org/iree/actions/runs/50779040334/job/156701108443) | [7m49s](https://github.com/iree-org/iree/actions/runs/50779494998/job/156703023888) | 16 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 462 | 0% (1/461) | yes | running |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 419 | 0% (0/418) | yes | running |

## Alerts

- **[stale-queued]** `Linux,X64,gfx1100,persistent-cache` oldest queued job observed waiting 6h12m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1100` oldest queued job observed waiting 6h12m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201,persistent-cache` oldest queued job observed waiting 4h38m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201` oldest queued job observed waiting 6h12m (> 2h00m)
- **[stale-queued]** `Linux,X64,iree-r9700` oldest queued job observed waiting 5h15m (> 2h00m)
- **[stale-queued]** `Linux,X64,rdna3` oldest queued job observed waiting 6h12m (> 2h00m)
- **[stale-queued]** `self-hosted,persistent-cache,Linux,X64` oldest queued job observed waiting 5h53m (> 2h00m)
- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 4h53m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 4h37m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 4h52m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 5h05m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 5h29m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 4h39m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
