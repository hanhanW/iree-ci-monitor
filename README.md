# iree-ci-monitor

_Updated: 2026-12-21 16:44 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 12 | 0 | — | — | 0 | [1h47m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890731) | [3h04m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279663) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 12 | 0 | — | — | 0 | [1h55m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279760) | [2h57m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890729) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 12 | 0 | — | — | 0 | [1h00m](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062782995) | [2h03m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072280339) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 6 | 0 | — | — | 0 | [30m07s](https://github.com/iree-org/iree/actions/runs/50907448070/job/157147811193) | [1h50m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279594) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 6 | 0 | — | — | 0 | [18m16s](https://github.com/iree-org/iree/actions/runs/50884718570/job/157071226344) | [1h36m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890693) | 0% (0/2) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 12 | 0 | — | — | 0 | [25m07s](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890675) | [1h21m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279469) | 0% (0/4) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 6 | 0 | — | — | 0 | [24m55s](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062783431) | [50m39s](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279382) | 0% (0/2) | `shark75-ci` |
| `azure-windows-scale` | ossci | 6 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50882237140/job/157056673868) | [5m35s](https://github.com/iree-org/iree/actions/runs/50885380733/job/157067627629) | 0% (0/2) | 6 |
| `azure-linux-scale` | ossci | 40 | 0 | — | — | 0 | [18s](https://github.com/iree-org/iree/actions/runs/50885380702/job/157067640410) | [2m33s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051469) | 0% (0/14) | 40 |
| `windows-2022` | github-hosted | 18 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50907448336/job/157143343029) | [1m56s](https://github.com/iree-org/iree/actions/runs/50882237140/job/157056673424) | 0% (0/6) | 18 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m51s](https://github.com/iree-org/iree/actions/runs/50907448336/job/157143343983) | [1m51s](https://github.com/iree-org/iree/actions/runs/50907448336/job/157143343983) | — | 1 |
| `macos-15` | github-hosted | 19 | 0 | — | — | 1 | [7s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383538) | [1m49s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571290) | 0% (0/6) | 19 |
| `ubuntu-24.04` | github-hosted | 142 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383379) | [1m28s](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890619) | 0% (0/42) | 142 |
| `ubuntu-24.04-arm` | github-hosted | 18 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051279) | [1m24s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571364) | 0% (0/6) | 18 |
| `ubuntu-latest` | github-hosted | 8 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50885379444/job/157067517306) | [11s](https://github.com/iree-org/iree/actions/runs/50884716147/job/157065215585) | 0% (0/8) | 8 |
| `Linux,X64,iree-w7900` | self-hosted | 6 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 6 | 0 | — | — | [1h47m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890731) | [3h07m](https://github.com/iree-org/iree/actions/runs/50878863304/job/157049686184) | [3h07m](https://github.com/iree-org/iree/actions/runs/50878863304/job/157049686184) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 6 | 0 | — | — | [38m34s](https://github.com/iree-org/iree/actions/runs/50878863304/job/157049686530) | [3h04m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279663) | [3h04m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279663) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 6 | 0 | — | — | [1h06m](https://github.com/iree-org/iree/actions/runs/50878863304/job/157049688322) | [2h58m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279757) | [2h58m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279757) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 6 | 0 | — | — | [54m42s](https://github.com/iree-org/iree/actions/runs/50907448070/job/157147811253) | [2h57m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890729) | [2h57m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890729) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 6 | 0 | — | — | [44m57s](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890534) | [2h05m](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062782805) | [2h05m](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062782805) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 6 | 0 | — | — | [31m19s](https://github.com/iree-org/iree/actions/runs/50907448070/job/157147811198) | [2h03m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072280339) | [2h03m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072280339) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 6 | 0 | — | — | [30m07s](https://github.com/iree-org/iree/actions/runs/50907448070/job/157147811193) | [1h50m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279594) | [1h50m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279594) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 6 | 0 | — | — | [18m16s](https://github.com/iree-org/iree/actions/runs/50884718570/job/157071226344) | [1h36m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890693) | [1h36m](https://github.com/iree-org/iree/actions/runs/50880445443/job/157057890693) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 6 | 0 | — | — | [12m45s](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062783336) | [1h27m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072280693) | [1h27m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072280693) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 6 | 0 | — | — | [6m41s](https://github.com/iree-org/iree/actions/runs/50878863304/job/157049686362) | [1h21m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279469) | [1h21m](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279469) | 2 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 6 | 0 | — | — | [24m55s](https://github.com/iree-org/iree/actions/runs/50882237427/job/157062783431) | [50m39s](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279382) | [50m39s](https://github.com/iree-org/iree/actions/runs/50885380702/job/157072279382) | 1 |
| `.github/workflows/ci.yml` | windows_x64_msvc / windows_x64_msvc | `azure-windows-scale` | 6 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/50882237140/job/157056673868) | [5m35s](https://github.com/iree-org/iree/actions/runs/50885380733/job/157067627629) | [5m35s](https://github.com/iree-org/iree/actions/runs/50885380733/job/157067627629) | 6 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 6 | 0 | — | — | [19s](https://github.com/iree-org/iree/actions/runs/50885380733/job/157067627214) | [4m42s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051638) | [4m42s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051638) | 6 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 6 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383489) | [3m15s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571496) | [3m15s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571496) | 6 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 6 | 0 | — | — | [23s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383676) | [3m09s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571587) | [3m09s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571587) | 6 |
| `.github/workflows/ci.yml` | runtime_small | `ubuntu-24.04` | 6 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065382989) | [2m53s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571305) | [2m53s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571305) | 6 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04 | `ubuntu-24.04` | 6 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383363) | [2m37s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571210) | [2m37s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571210) | 6 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 6 | 0 | — | — | [27s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065384173) | [2m33s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051469) | [2m33s](https://github.com/iree-org/iree/actions/runs/50878863178/job/157045051469) | 6 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 6 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383400) | [2m29s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571320) | [2m29s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571320) | 6 |
| `.github/workflows/ci.yml` | runtime_wasm :: wasm32 | `ubuntu-24.04` | 6 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50884719090/job/157065383022) | [2m14s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571206) | [2m14s](https://github.com/iree-org/iree/actions/runs/50880445405/job/157050571206) | 6 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 460 | 0% (0/460) |  | 1h33m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 390 | 0% (0/390) |  | 2h14m ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 1h50m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 2h57m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 1h36m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 2h03m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 3h04m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 1h21m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
