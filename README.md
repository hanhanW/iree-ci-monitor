# iree-ci-monitor

_Updated: 2026-12-22 22:08 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,iree-r9700` | self-hosted | 4 | 0 | — | — | 0 | [6h02m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294402) | [6h12m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 8 | 0 | — | — | 0 | [5h36m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294573) | [6h09m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | 0% (0/6) | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 4 | 0 | — | — | 0 | [5h54m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041458) | [6h01m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294613) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 8 | 0 | — | — | 0 | [46m39s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041495) | [1h20m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294738) | 0% (0/6) | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 8 | 0 | — | — | 0 | [44m43s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294791) | [1h17m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042404) | 0% (0/6) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 8 | 0 | — | — | 0 | [14m20s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294400) | [53m40s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041498) | 0% (0/6) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 4 | 0 | — | — | 0 | [13m07s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041423) | [20m19s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294614) | 0% (0/3) | `shark55-ci` |
| `azure-linux-scale` | ossci | 28 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033596319) | [1m41s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997431769) | 0% (0/22) | 28 |
| `ubuntu-24.04-arm` | github-hosted | 15 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997428522) | [1m26s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257935) | 0% (0/9) | 15 |
| `macos-15` | github-hosted | 14 | 0 | — | — | 1 | [12s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033595551) | [45s](https://github.com/iree-org/iree/actions/runs/51253548972/job/158318714164) | 0% (0/9) | 14 |
| `ubuntu-24.04` | github-hosted | 93 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043264264) | [37s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257668) | 0% (0/65) | 93 |
| `ubuntu-latest` | github-hosted | 9 | 0 | — | — | 0 | [6s](https://github.com/iree-org/iree/actions/runs/51168922414/job/158033396359) | [23s](https://github.com/iree-org/iree/actions/runs/51165661197/job/158022134921) | 0% (0/9) | 9 |
| `windows-2022` | github-hosted | 14 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997428552) | [23s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257989) | 0% (0/9) | 14 |
| `azure-windows-scale` | ossci | 4 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997429296) | [2s](https://github.com/iree-org/iree/actions/runs/51165481360/job/158021691866) | 0% (0/3) | 4 |
| `Linux,X64,iree-w7900` | self-hosted | 4 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 4 | 0 | — | — | [6h02m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294402) | [6h12m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | [6h12m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [5h58m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294760) | [6h09m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | [6h09m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 4 | 0 | — | — | [5h54m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041458) | [6h01m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294613) | [6h01m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294613) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [5h34m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041682) | [5h36m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294573) | [5h36m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294573) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 4 | 0 | — | — | [1h12m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042354) | [1h20m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294738) | [1h20m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294738) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 4 | 0 | — | — | [1h16m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294693) | [1h17m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042404) | [1h17m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042404) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 4 | 0 | — | — | [44m43s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294791) | [57m27s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041671) | [57m27s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041671) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 0 | — | — | [26m46s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294563) | [53m40s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041498) | [53m40s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041498) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 4 | 0 | — | — | [46m39s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041495) | [51m03s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294859) | [51m03s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294859) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 0 | — | — | [14m20s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294400) | [20m51s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042126) | [20m51s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042126) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 4 | 0 | — | — | [13m07s](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041423) | [20m19s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294614) | [20m19s](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294614) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 4 | 0 | — | — | [1m37s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997429420) | [1m52s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258624) | [1m52s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258624) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 4 | 0 | — | — | [1m34s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258609) | [1m41s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997431769) | [1m41s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997431769) | 4 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 4 | 0 | — | — | [14s](https://github.com/iree-org/iree/actions/runs/51165481360/job/158021689283) | [1m41s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257926) | [1m41s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257926) | 4 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 4 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51165481360/job/158021688912) | [1m39s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257878) | [1m39s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257878) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 4 | 0 | — | — | [1m30s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258400) | [1m37s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997429287) | [1m37s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997429287) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 4 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033596319) | [1m32s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258515) | [1m32s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258515) | 4 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 3 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/51165481360/job/158021691632) | [1m32s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258702) | [1m32s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022258702) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 4 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033595424) | [1m26s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257935) | [1m26s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257935) | 4 |
| `.github/workflows/ci.yml` | runtime_small | `ubuntu-24.04` | 4 | 0 | — | — | [9s](https://github.com/iree-org/iree/actions/runs/51158495689/job/157997427731) | [1m18s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257703) | [1m18s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257703) | 4 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 424 | 0% (0/424) |  | 2h44m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 513 | 0% (0/513) |  | 7h21m ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 1h20m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 6h01m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 6h09m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 6h12m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 1h17m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
