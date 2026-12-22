# iree-ci-monitor

_Updated: 2026-12-22 15:14 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 24 | 0 | — | — | 0 | [3h13m](https://github.com/iree-org/iree/actions/runs/51075765619/job/157714347464) | [5h57m](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677336244) | 0% (0/8) | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 24 | 0 | — | — | 0 | [3h17m](https://github.com/iree-org/iree/actions/runs/51075765619/job/157714347347) | [5h53m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934977) | 0% (0/8) | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 12 | 4 | [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | 2026-12-22 15:13 PST | 0 | [3h16m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934515) | [5h06m](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653663) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 24 | 7 | [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | 2026-12-22 15:13 PST | 0 | [3h14m](https://github.com/iree-org/iree/actions/runs/51074573029/job/157711102919) | [4h50m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679123) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 12 | 3 | [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263998) | 2026-12-22 15:13 PST | 0 | [2h47m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934733) | [4h43m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709711834) | 0% (0/1) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 24 | 0 | — | — | 1 | [58m07s](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677335727) | [3h59m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714678702) | 0% (0/8) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 12 | 0 | — | — | 0 | [1h30m](https://github.com/iree-org/iree/actions/runs/51074573029/job/157711102188) | [3h29m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934754) | 0% (0/4) | `shark55-ci` |
| `ubuntu-24.04` | github-hosted | 256 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263926) | [9m33s](https://github.com/iree-org/iree/actions/runs/51075765530/job/157708184753) | 0% (0/82) | 256 |
| `azure-windows-scale` | ossci | 11 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033596498) | [8m57s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708359082) | 0% (0/4) | 11 |
| `ubuntu-latest` | github-hosted | 18 | 0 | — | — | 0 | [23s](https://github.com/iree-org/iree/actions/runs/51165661197/job/158022134921) | [8m51s](https://github.com/iree-org/iree/actions/runs/51077960955/job/157715265473) | 0% (0/12) | 18 |
| `macos-15` | github-hosted | 33 | 0 | — | — | 0 | [1m43s](https://github.com/iree-org/iree/actions/runs/51075765530/job/157708184836) | [8m20s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358946) | 0% (0/12) | 33 |
| `ubuntu-24.04-arm` | github-hosted | 33 | 0 | — | — | 0 | [22s](https://github.com/iree-org/iree/actions/runs/51075765530/job/157708185073) | [7m47s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347204) | 0% (0/12) | 33 |
| `windows-2022` | github-hosted | 33 | 0 | — | — | 0 | [30s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257850) | [7m44s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347610) | 0% (0/12) | 33 |
| `azure-linux-scale` | ossci | 71 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51168923403/job/158033596252) | [1m47s](https://github.com/iree-org/iree/actions/runs/51074572750/job/157703759402) | 0% (0/29) | 71 |
| `Linux,X64,iree-w7900` | self-hosted | 12 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `openssf-scorecard` | pull_request |
| [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `openssf-scorecard` | pull_request |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263937) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263954) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263998) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043264187) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294402) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294573) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294613) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `main` | push |
| [1h57m](https://github.com/iree-org/iree/actions/runs/51165481480/job/158043294760) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `main` | push |
| [1h47m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041444) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |
| [1h47m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041458) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `main` | push |
| [1h47m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051041682) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `main` | push |
| [1h47m](https://github.com/iree-org/iree/actions/runs/51168923416/job/158051042384) | 2026-12-22 15:13 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `main` | push |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 12 | 0 | — | — | [4h06m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709712150) | [5h57m](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677336244) | [6h28m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679221) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 12 | 0 | — | — | [3h24m](https://github.com/iree-org/iree/actions/runs/51072745984/job/157730004894) | [5h49m](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653978) | [5h53m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934977) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 12 | 4 | [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711157) | 2026-12-22 15:13 PST | [3h16m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934515) | [5h06m](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653663) | [5h06m](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653663) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 12 | 0 | — | — | [3h12m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709712033) | [5h06m](https://github.com/iree-org/iree/actions/runs/51072745984/job/157730005026) | [5h45m](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677336297) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 12 | 0 | — | — | [3h07m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709712195) | [5h00m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679229) | [6h29m](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677336470) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 12 | 4 | [2h53m](https://github.com/iree-org/iree/actions/runs/51158495603/job/158002711744) | 2026-12-22 15:13 PST | [4h07m](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653986) | [4h58m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724935069) | [4h58m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724935069) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 12 | 3 | [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263954) | 2026-12-22 15:13 PST | [2h13m](https://github.com/iree-org/iree/actions/runs/51074573029/job/157711102368) | [4h50m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679123) | [4h50m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679123) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 12 | 3 | [1h57m](https://github.com/iree-org/iree/actions/runs/51165661397/job/158043263998) | 2026-12-22 15:13 PST | [2h47m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934733) | [4h43m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709711834) | [4h43m](https://github.com/iree-org/iree/actions/runs/51074567489/job/157709711834) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 12 | 0 | — | — | [46m12s](https://github.com/iree-org/iree/actions/runs/51070180732/job/157693653448) | [3h33m](https://github.com/iree-org/iree/actions/runs/51075765619/job/157714346608) | [3h59m](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714678702) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 12 | 0 | — | — | [1h30m](https://github.com/iree-org/iree/actions/runs/51074573029/job/157711102188) | [3h29m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934754) | [4h05m](https://github.com/iree-org/iree/actions/runs/51065199291/job/157677335945) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 12 | 0 | — | — | [59m58s](https://github.com/iree-org/iree/actions/runs/51075757126/job/157714679017) | [3h19m](https://github.com/iree-org/iree/actions/runs/51074573029/job/157711102240) | [4h00m](https://github.com/iree-org/iree/actions/runs/51077288695/job/157724934710) | 2 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 11 | 0 | — | — | [1m55s](https://github.com/iree-org/iree/actions/runs/51074567576/job/157703688388) | [15m03s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358456) | [15m03s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358456) | 11 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: tracy | `ubuntu-24.04` | 11 | 0 | — | — | [1m06s](https://github.com/iree-org/iree/actions/runs/51075765530/job/157708184618) | [13m39s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358396) | [13m39s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358396) | 11 |
| `.github/workflows/ci.yml` | runtime_wasm :: wasm32 | `ubuntu-24.04` | 11 | 0 | — | — | [32s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257579) | [12m18s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347646) | [12m18s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347646) | 11 |
| `.github/workflows/pkgci.yml` | setup / setup | `ubuntu-24.04` | 11 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51165661397/job/158022119367) | [10m43s](https://github.com/iree-org/iree/actions/runs/51072745984/job/157714928196) | [10m43s](https://github.com/iree-org/iree/actions/runs/51072745984/job/157714928196) | 11 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04 | `ubuntu-24.04` | 11 | 0 | — | — | [37s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257668) | [10m36s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347540) | [10m36s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347540) | 11 |
| `.github/workflows/lint.yml` | pre-commit | `ubuntu-24.04` | 7 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/51074567002/job/157703537774) | [10m33s](https://github.com/iree-org/iree/actions/runs/51072745784/job/157714898054) | [10m33s](https://github.com/iree-org/iree/actions/runs/51072745784/job/157714898054) | 7 |
| `.github/workflows/ci.yml` | runtime_small | `ubuntu-24.04` | 11 | 0 | — | — | [1m09s](https://github.com/iree-org/iree/actions/runs/51075756938/job/157708358153) | [10m16s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347019) | [10m16s](https://github.com/iree-org/iree/actions/runs/51077288659/job/157716347019) | 11 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 11 | 0 | — | — | [42s](https://github.com/iree-org/iree/actions/runs/51165660896/job/158022257927) | [9m42s](https://github.com/iree-org/iree/actions/runs/51072745985/job/157722280738) | [9m42s](https://github.com/iree-org/iree/actions/runs/51072745985/job/157722280738) | 11 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 11 | 0 | — | — | [2m36s](https://github.com/iree-org/iree/actions/runs/51074567576/job/157703688699) | [9m34s](https://github.com/iree-org/iree/actions/runs/51072745985/job/157722280898) | [9m34s](https://github.com/iree-org/iree/actions/runs/51072745985/job/157722280898) | 11 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 481 | 0% (0/480) | yes | running |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 596 | 0% (0/596) |  | 27m37s ago |

## Alerts

- **[stale-queued]** `Linux,X64,gfx1201` oldest queued job observed waiting 2h53m (> 2h00m)
- **[stale-queued]** `Linux,X64,iree-r9700` oldest queued job observed waiting 2h53m (> 2h00m)
- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 3h29m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 5h57m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 4h43m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 4h50m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 5h06m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 5h53m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 3h59m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
