# iree-ci-monitor

_Updated: 2026-12-18 14:07 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 34 | 0 | — | — | 1 | [4h14m](https://github.com/iree-org/iree/actions/runs/50340682850/job/155304660115) | [6h08m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246112820) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 34 | 0 | — | — | 0 | [3h55m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311824922) | [6h06m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246113043) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 34 | 0 | — | — | 0 | [2h41m](https://github.com/iree-org/iree/actions/runs/50340667333/job/155298649594) | [4h25m](https://github.com/iree-org/iree/actions/runs/50323186696/job/155237129613) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 17 | 0 | — | — | 0 | [1h50m](https://github.com/iree-org/iree/actions/runs/50340701055/job/155318696173) | [3h48m](https://github.com/iree-org/iree/actions/runs/50335414119/job/155280032866) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 17 | 0 | — | — | 0 | [1h49m](https://github.com/iree-org/iree/actions/runs/50340701055/job/155318696038) | [3h15m](https://github.com/iree-org/iree/actions/runs/50340682850/job/155304660237) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 17 | 0 | — | — | 0 | [1h53m](https://github.com/iree-org/iree/actions/runs/50334570708/job/155278040278) | [3h08m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311823753) | 0% (0/2) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 34 | 0 | — | — | 0 | [1h31m](https://github.com/iree-org/iree/actions/runs/50340682850/job/155304659878) | [2h30m](https://github.com/iree-org/iree/actions/runs/50339965550/job/155299363201) | 0% (0/4) | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 119 | 0 | — | — | 1 | [1m47s](https://github.com/iree-org/iree/actions/runs/50323186558/job/155231319005) | [24m44s](https://github.com/iree-org/iree/actions/runs/50340695581/job/155294947899) | 0% (0/14) | 114 |
| `macos-15` | github-hosted | 58 | 0 | — | — | 1 | [1m12s](https://github.com/iree-org/iree/actions/runs/50340682763/job/155293238458) | [7m48s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293568860) | 0% (0/6) | 55 |
| `ubuntu-24.04-arm` | github-hosted | 57 | 0 | — | — | 0 | [1m24s](https://github.com/iree-org/iree/actions/runs/50339965631/job/155291356326) | [7m42s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293568817) | 0% (0/6) | 54 |
| `windows-2022` | github-hosted | 57 | 0 | — | — | 0 | [53s](https://github.com/iree-org/iree/actions/runs/50340667573/job/155293053856) | [7m38s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293568965) | 0% (0/6) | 54 |
| `ubuntu-24.04` | github-hosted | 389 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/50335414119/job/155280032593) | [6m58s](https://github.com/iree-org/iree/actions/runs/50340667333/job/155298649599) | 0% (0/42) | 380 |
| `azure-windows-scale` | ossci | 19 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50340667573/job/155293054521) | [33s](https://github.com/iree-org/iree/actions/runs/50335476774/job/155275283983) | 0% (0/2) | 19 |
| `ubuntu-latest` | github-hosted | 15 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50323185611/job/155231145223) | [21s](https://github.com/iree-org/iree/actions/runs/50324139053/job/155234476165) | 0% (0/6) | 15 |
| `Linux,X64,iree-w7900` | self-hosted | 17 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 17 | 0 | — | — | [4h17m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311825165) | [6h16m](https://github.com/iree-org/iree/actions/runs/50323186696/job/155237129864) | [6h29m](https://github.com/iree-org/iree/actions/runs/50292645597/job/155131537534) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 17 | 0 | — | — | [3h56m](https://github.com/iree-org/iree/actions/runs/50334570708/job/155278040607) | [6h06m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246113043) | [6h18m](https://github.com/iree-org/iree/actions/runs/50323186696/job/155237129893) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 17 | 0 | — | — | [3h45m](https://github.com/iree-org/iree/actions/runs/50338559388/job/155289715643) | [5h13m](https://github.com/iree-org/iree/actions/runs/50323186696/job/155237129827) | [8h06m](https://github.com/iree-org/iree/actions/runs/50292645597/job/155131537330) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 17 | 0 | — | — | [4h14m](https://github.com/iree-org/iree/actions/runs/50340682850/job/155304660115) | [5h00m](https://github.com/iree-org/iree/actions/runs/50339965550/job/155299363760) | [5h35m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246112912) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 17 | 0 | — | — | [2h25m](https://github.com/iree-org/iree/actions/runs/50292645597/job/155131537360) | [4h25m](https://github.com/iree-org/iree/actions/runs/50323186696/job/155237129613) | [5h18m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246113428) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 17 | 0 | — | — | [3h17m](https://github.com/iree-org/iree/actions/runs/50347752194/job/155324385763) | [3h57m](https://github.com/iree-org/iree/actions/runs/50339965550/job/155299364049) | [4h50m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246112809) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 17 | 0 | — | — | [1h50m](https://github.com/iree-org/iree/actions/runs/50340701055/job/155318696173) | [3h48m](https://github.com/iree-org/iree/actions/runs/50335414119/job/155280032866) | [4h38m](https://github.com/iree-org/iree/actions/runs/50325599028/job/155246112948) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 17 | 0 | — | — | [1h49m](https://github.com/iree-org/iree/actions/runs/50340701055/job/155318696038) | [3h15m](https://github.com/iree-org/iree/actions/runs/50340682850/job/155304660237) | [3h16m](https://github.com/iree-org/iree/actions/runs/50339857322/job/155294010288) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 17 | 0 | — | — | [1h53m](https://github.com/iree-org/iree/actions/runs/50334570708/job/155278040278) | [3h08m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311823753) | [3h31m](https://github.com/iree-org/iree/actions/runs/50339965550/job/155299363357) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 17 | 0 | — | — | [2h05m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311823909) | [2h36m](https://github.com/iree-org/iree/actions/runs/50340667333/job/155298649671) | [2h53m](https://github.com/iree-org/iree/actions/runs/50338559388/job/155289715740) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 17 | 0 | — | — | [1h18m](https://github.com/iree-org/iree/actions/runs/50292645597/job/155131537166) | [2h16m](https://github.com/iree-org/iree/actions/runs/50340695581/job/155317480909) | [2h26m](https://github.com/iree-org/iree/actions/runs/50340675445/job/155311824490) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 19 | 0 | — | — | [2m00s](https://github.com/iree-org/iree/actions/runs/50347741979/job/155316797149) | [25m36s](https://github.com/iree-org/iree/actions/runs/50340700683/job/155293565883) | [28m43s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293569487) | 18 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 18 | 0 | — | — | [2m25s](https://github.com/iree-org/iree/actions/runs/50335408290/job/155273991909) | [24m44s](https://github.com/iree-org/iree/actions/runs/50340695581/job/155294947899) | [28m17s](https://github.com/iree-org/iree/actions/runs/50340701055/job/155295487282) | 18 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 19 | 0 | — | — | [1m34s](https://github.com/iree-org/iree/actions/runs/50335414286/job/155273947095) | [19m16s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293901213) | [22m57s](https://github.com/iree-org/iree/actions/runs/50340682763/job/155293239023) | 18 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 19 | 0 | — | — | [1m38s](https://github.com/iree-org/iree/actions/runs/50335414286/job/155273947003) | [17m47s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293901040) | [30m38s](https://github.com/iree-org/iree/actions/runs/50340700683/job/155293565717) | 18 |
| `.github/workflows/ci.yml` | linux_x64_clang_tsan / linux_x64_clang_tsan | `azure-linux-scale` | 4 | 0 | — | — | [12m25s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293901231) | [15m22s](https://github.com/iree-org/iree/actions/runs/50340700683/job/155293566206) | [15m22s](https://github.com/iree-org/iree/actions/runs/50340700683/job/155293566206) | 4 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 19 | 0 | — | — | [57s](https://github.com/iree-org/iree/actions/runs/50347752421/job/155316910205) | [11m57s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293569150) | [29m17s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293901217) | 18 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 19 | 0 | — | — | [1m33s](https://github.com/iree-org/iree/actions/runs/50323186558/job/155231318975) | [8m56s](https://github.com/iree-org/iree/actions/runs/50340700683/job/155293566122) | [31m30s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293901284) | 18 |
| `.github/workflows/ci.yml` | runtime_tracing :: windows-2022 :: tracy | `windows-2022` | 19 | 0 | — | — | [1m04s](https://github.com/iree-org/iree/actions/runs/50338559410/job/155284964446) | [8m08s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293568947) | [8m47s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293900832) | 18 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 19 | 0 | — | — | [57s](https://github.com/iree-org/iree/actions/runs/50339857177/job/155289379006) | [7m59s](https://github.com/iree-org/iree/actions/runs/50340674561/job/155293569009) | [9m23s](https://github.com/iree-org/iree/actions/runs/50340695644/job/155293900802) | 18 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 604 | 0% (1/603) | yes | running |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 501 | 0% (0/501) |  | 58m47s ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 3h48m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 6h08m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 3h15m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 4h25m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 3h08m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 6h06m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 2h30m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
